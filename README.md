# Distributed Chat with gRPC on AWS

Real-time chat for many simultaneous clients, built on **gRPC bidirectional streaming**. The infrastructure is provisioned as code with **AWS CloudFormation** and the server runs on **EC2**.

Built for a Cloud Computing course.

## Stack

- Python 3.10+, gRPC, Protocol Buffers
- AWS EC2, AWS CloudFormation (VPC, subnet, internet gateway, security group)
- Amazon Linux on EC2 (installed via `yum` in the template)

## Features

- Multiple clients chatting at the same time
- Real-time delivery through a bidirectional gRPC stream
- Whole infrastructure created from one YAML template
- Instance clones this repository and starts the server on boot

## Architecture

```
client ──┐
client ──┼──► gRPC :50051 ──► chat_server.py (EC2, public subnet)
client ──┘                         ▲
                                   │ provisioned by
                         infra/cloudformation.yaml
                (VPC · Subnet · IGW · Route table · Security Group)
```

## Project structure

```
chat-distribuido-grpc/
├── client/chat_client.py     # terminal client
├── server/chat_server.py     # gRPC server
├── proto/chat.proto          # service contract (+ generated stubs)
├── infra/cloudformation.yaml # infrastructure as code
└── relatorio.md              # course report (Portuguese)
```

## Run locally

Server:

```bash
cd server
pip install -r requirements.txt
python chat_server.py
```

Client (in another terminal; open several to chat):

```bash
cd client
pip install -r requirements.txt
python chat_client.py                                  # connects to localhost:50051
CHAT_SERVER=<ec2-public-ip>:50051 python chat_client.py  # connects to the cloud server
```

## Deploy on AWS

```bash
aws cloudformation deploy \
  --template-file infra/cloudformation.yaml \
  --stack-name grpc-chat \
  --parameter-overrides KeyName=<your-ec2-key-pair>
```

Then point the client at the instance's public IP with `CHAT_SERVER`.

## What was tested

- Two or more clients exchanging messages at the same time
- Server logs followed with `tail -f server.log`
- Automatic deploy from the Git repository on the EC2 instance
- SSH access to the instance with a key pair

## Limitations

- The channel is not encrypted (`insecure_channel`); production use would need TLS.
- Port 50051 is open to `0.0.0.0/0`, which is fine for a course demo but should be restricted in a real deployment.
