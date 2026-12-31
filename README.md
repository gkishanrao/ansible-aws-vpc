# Ansible AWS VPC Provisioning

Ansible playbooks that provision a complete AWS network (VPC, subnets, route tables, Internet Gateway and NAT Gateway) plus an optional Bastion host.

## Repository layout

| File | Purpose |
|------|---------|
| [vpc_setup.yml](vpc_setup.yml) | Playbook that builds the VPC and all networking components |
| [vars/vpc_setup.txt](vars/vpc_setup.txt) | Variables for the VPC playbook (CIDRs, region, AZs, state) |
| [bastion_setup.yml](bastion_setup.yml) | Playbook that creates a security group and a Bastion EC2 instance |
| [vars/bastion_setup.txt](vars/bastion_setup.txt) | Variables for the Bastion playbook |

## Architecture

```
                         Internet
                             |
                    [ Internet Gateway ]  (vprofile-igw)
                             |
 +---------------------- VPC 172.20.0.0/16 (vprofile-vpc) ----------------------+
 |                                                                              |
 |  Public Route Table (vprofile-public-rt)   0.0.0.0/0 -> Internet Gateway     |
 |   - vprofile-pubsub1  172.20.1.0/24  us-east-1a  (hosts the NAT Gateway)     |
 |   - vprofile-pubsub2  172.20.2.0/24  us-east-1b                              |
 |   - vprofile-pubsub3  172.20.3.0/24  us-east-1c                              |
 |   - vprofile-pubsub4  172.20.4.0/24  us-east-1a                              |
 |                                                                              |
 |  [ NAT Gateway + Elastic IP ]  (vprofile-nat-gw / vprofile-nat-eip)          |
 |                                                                              |
 |  Private Route Table (vprofile-private-rt)  0.0.0.0/0 -> NAT Gateway         |
 |   - vprofile-privsub1 172.20.5.0/24  us-east-1a                              |
 |   - vprofile-privsub2 172.20.6.0/24  us-east-1b                              |
 +------------------------------------------------------------------------------+
```

## AWS resources provisioned

`vpc_setup.yml` creates, in order:

1. **VPC** – `vprofile-vpc` (`172.20.0.0/16`) with DNS support and DNS hostnames enabled.
2. **Public subnets (4)** – `vprofile-pubsub1`–`4`, with auto-assign public IP enabled.
3. **Private subnets (2)** – `vprofile-privsub1`–`2`, no public IP.
4. **Internet Gateway** – `vprofile-igw`, attached to the VPC.
5. **Public route table** – `vprofile-public-rt`, associated with all public subnets, default route `0.0.0.0/0` via the Internet Gateway.
6. **Elastic IP** – `vprofile-nat-eip` (reused if one with that tag already exists).
7. **NAT Gateway** – `vprofile-nat-gw`, placed in public subnet 1 using the Elastic IP.
8. **Private route table** – `vprofile-private-rt`, associated with the private subnets, default route `0.0.0.0/0` via the NAT Gateway.
9. **Summary output** – prints the IDs of everything created (VPC, subnets, IGW, route tables, NAT GW, EIP).

`bastion_setup.yml` (optional) creates:

1. A **security group** (`bastion-sg`) allowing SSH (22) only from your management IP; all egress allowed.
2. A **Bastion EC2 instance** in a public subnet with a public IP, then prints its instance ID, public IP and security group ID.

## Prerequisites

- Ansible (ansible-core 2.14+ recommended)
- Python 3 with `boto3` and `botocore`
- The `amazon.aws` Ansible collection
- AWS credentials with permission to manage EC2/VPC resources
- (Bastion only) An existing EC2 key pair in the target region

```bash
pip install ansible boto3 botocore
ansible-galaxy collection install amazon.aws
```

Configure AWS credentials using one of:

```bash
aws configure
# or
export AWS_ACCESS_KEY_ID=<your-access-key>
export AWS_SECRET_ACCESS_KEY=<your-secret-key>
export AWS_DEFAULT_REGION=us-east-1
```

> Never commit AWS credentials to the repository.

## Configuration

### VPC variables – `vars/vpc_setup.txt`

| Variable | Default | Description |
|----------|---------|-------------|
| `vpc_name` | `vprofile-vpc` | Name tag of the VPC |
| `vpc_cidr` | `172.20.0.0/16` | VPC CIDR block |
| `PubSub1Cidr` – `PubSub4Cidr` | `172.20.1.0/24` – `172.20.4.0/24` | Public subnet CIDRs |
| `PrivSub1Cidr`, `PrivSub2Cidr` | `172.20.5.0/24`, `172.20.6.0/24` | Private subnet CIDRs |
| `vpc_region` | `us-east-1` | AWS region |
| `Zone1`, `Zone2`, `Zone3` | `us-east-1a`, `us-east-1b`, `us-east-1c` | Availability zones |
| `state` | `present` | `present` creates the VPC, `absent` removes it |

### Bastion variables – `vars/bastion_setup.txt`

| Variable | Description |
|----------|-------------|
| `bastion_ami` | AMI ID for the instance (must exist in the region) |
| `region` | AWS region |
| `MPIP` | Your management public IP in CIDR form (e.g. `x.x.x.x/32`) allowed to SSH |
| `bastion_instance_type` | Instance type (default `t3.micro`) |
| `bastion_name` | Name tag of the instance |
| `bastion_key_name` | Existing EC2 key pair name |
| `vpc_id` | **Add this.** ID of the VPC created by `vpc_setup.yml` |
| `public_subnet_id` | **Add this.** ID of a public subnet (e.g. `vprofile-pubsub1`) |

`vpc_id` and `public_subnet_id` are required by `bastion_setup.yml` but are not in the default vars file. Copy them from the output of the VPC playbook and add them to `vars/bastion_setup.txt`:

```yaml
vpc_id: "<vpc-id-from-vpc-playbook-output>"
public_subnet_id: "<public-subnet-id-from-vpc-playbook-output>"
```

## Usage

### 1. Provision the VPC and networking

```bash
ansible-playbook vpc_setup.yml
```

Optional syntax check and dry run:

```bash
ansible-playbook vpc_setup.yml --syntax-check
ansible-playbook vpc_setup.yml --check
```

> `--check` mode cannot fully validate later tasks because they depend on IDs of resources not yet created.

On success the final task prints the IDs of all resources created.

### 2. (Optional) Provision the Bastion host

After adding `vpc_id` and `public_subnet_id` to `vars/bastion_setup.txt`:

```bash
ansible-playbook bastion_setup.yml
```

Connect with:

```bash
ssh -i <path-to-key>.pem ec2-user@<bastion-public-ip>
```

## Verify

```bash
aws ec2 describe-vpcs --filters "Name=tag:Name,Values=vprofile-vpc" --region us-east-1
aws ec2 describe-subnets --filters "Name=tag:Name,Values=vprofile-*" --region us-east-1
aws ec2 describe-nat-gateways --filter "Name=tag:Name,Values=vprofile-nat-gw" --region us-east-1
```

Or review the resources in the AWS Console under **VPC**.

## Cleanup

Resources are billed while they exist (the NAT Gateway and Elastic IP in particular). To remove them, delete in reverse order of creation: terminate the Bastion instance and delete `bastion-sg`, then delete the NAT Gateway, release the Elastic IP, delete the route tables, Internet Gateway, subnets, and finally the VPC. The AWS Console or CLI can be used for this.

## Notes

- The NAT Gateway lives in a single AZ (public subnet 1), so private subnets depend on that AZ for outbound internet access.
- Playbooks run against `localhost` and are idempotent; re-running them will not duplicate resources.
