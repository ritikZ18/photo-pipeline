# photo-pipeline

A tiny, real, event-driven AWS architecture running entirely on floci — built
so you can *see* how AWS services talk to each other, not just read about it.

## The architecture

```
   you                 S3                Lambda            DynamoDB
   │                    │                  │                  │
   │  aws s3 cp          │                  │                  │
   ├────────────────────►│                  │                  │
   │                    │  ObjectCreated    │                  │
   │                    │  event            │                  │
   │                    ├──────────────────►│                  │
   │                    │                  │  put_item()       │
   │                    │                  ├─────────────────►│
   │                    │                  │                  │
   │                    │                  │   SNS                SQS
   │                    │                  │    │                  │
   │                    │                  │  publish()            │
   │                    │                  ├───────────►│           │
   │                    │                  │            │  fan-out  │
   │                    │                  │            ├──────────►│
   │                                                                 │
   │                                                      you poll  │
   │◄────────────────────────────────────────────────────────────────┘
```

Five services, one event: an **S3** upload fires a notification straight to
**Lambda**. The Lambda writes a row to **DynamoDB** (the "system of record")
and publishes a message to **SNS** (the "broadcast"). SNS fans that message
out to an **SQS** queue, which any number of downstream consumers could read
from independently — here it's just `poll_queue.py` standing in for "some
other service that cares."

This is the same decoupled pattern real production systems use: the producer
(S3/Lambda) never needs to know who's listening on the other end of SNS/SQS.

## How this maps onto floci internally

Recall floci's two-lane model:

| Service   | Lane                | What actually happens                                  |
|-----------|--------------------|---------------------------------------------------------|
| S3        | stateless, in-process | floci stores the object and tracks bucket notification config itself |
| DynamoDB  | stateless, in-process | floci stores the item in its own state store            |
| SNS       | stateless, in-process | floci manages topics/subscriptions itself                |
| SQS       | stateless, in-process | floci manages the queue and message visibility itself    |
| Lambda    | **Docker-backed**    | floci starts a **real container** running your `handler.py` via the host Docker socket, with `AWS_ENDPOINT_URL` pre-wired so it can call back into floci |

So when you upload a file, floci's router fires the S3 event, hands it to a
real Lambda container it just spun up, and that container — using plain
`boto3` like it would in production — calls back into floci's own SNS/DynamoDB
endpoints to keep going. That callback loop is the whole point of the demo.

## Project layout

```
photo-pipeline/
├── README.md
├── setup.sh          # provisions everything (run once)
├── test-upload.sh    # triggers the pipeline with a test file
├── teardown.sh        # deletes everything setup.sh created
├── lambda/
│   └── handler.py     # the function S3 invokes
└── consumer/
    └── poll_queue.py  # reads the SNS->SQS fan-out, simulating a downstream service
```

## Running it

Assumes `floci-stack` is already up (`./floci.sh up` from that folder).
This project is independent of where floci lives — it just talks to
`http://localhost:4566`.

```bash
cd ~/development/aws-projects/photo-pipeline
chmod +x setup.sh test-upload.sh teardown.sh

./setup.sh
```

`setup.sh` walks through, in order: create bucket → create table → create
topic → create queue → subscribe queue to topic → create IAM role → zip and
deploy the Lambda → grant S3 permission to invoke it → wire the bucket
notification to the Lambda. It prints the queue URL at the end — you'll need
it for the consumer.

**Terminal 1 — watch events arrive:**
```bash
export AWS_ENDPOINT_URL=http://localhost:4566
export AWS_ACCESS_KEY_ID=test AWS_SECRET_ACCESS_KEY=test AWS_DEFAULT_REGION=us-east-1
QUEUE_URL=<paste the queue URL from setup.sh output>
python3 consumer/poll_queue.py
```

**Terminal 2 — trigger the pipeline:**
```bash
./test-upload.sh
```

Within a few seconds you should see:
1. `test-upload.sh` print the DynamoDB row that the Lambda wrote
2. `poll_queue.py` (terminal 1) print the matching event it received via SNS → SQS

That round trip — S3 to Lambda to DynamoDB+SNS to SQS to your own script — is
the whole architecture, observable end to end.

## Debugging

If `test-upload.sh` doesn't show a DynamoDB row, the Lambda likely errored.
Check its output:
```bash
cd ../../floci-stack   # or wherever your floci-stack folder is
./floci.sh logs
```

## Cleaning up

```bash
./teardown.sh
```

This removes the bucket, table, topic, queue, role, and function — floci
itself keeps running so you can build the next project without restarting it.

## Where to go from here

Once this clicks, good next steps that reuse the same pattern:
- Add an **API Gateway** in front, so an HTTP POST (not just `aws s3 cp`)
  triggers the same flow.
- Swap the SQS consumer for a **second Lambda** subscribed to the SNS topic,
  so it's Lambda-to-Lambda communication instead of script-to-queue.
- Add a **Step Functions** state machine that orchestrates S3 → Lambda →
  DynamoDB as explicit steps instead of implicit event wiring, to see the
  difference between event-driven and orchestrated architectures.