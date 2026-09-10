# Designing a Geospatial Data Platform for Environmental Monitoring

## Context

In relation to hydrotwin App developp for the 11th Hackathon (link : https://github.com/Leny73/hydro-twin), we plan an extenstion to be able to query historical data in the form of datables (storing vectors), unstructured json metadata or rasters.

The idea is to have a fail-safe platform that is accessible 24/7:
* **Kubernetes** cluster whose node are provided by a cloud infrastructure. Here there we will be deploying Spark and Trino contenairs and we'll be doing extensive data-ops effort to maintain, monitor and audit the jobs
* **S3 object storage** for query to store the objects we are working on.
This S3 will also be in the form of a cluster but we won't have to worry about the storage distruibution in itself as well as ACID properties but we'll monitor total storage space, versionning, snapshots, lifecycle policies and data encryption 

Data privacy is if no concern if we keep our use case, but several others such as defense related contract could include them so a basic architecture we'll be shown.


<workflow chart>

Architecture:
- one repo for infrastrture (called hydro-twin-infrastcture) : this is the Terraform provisioning

<repo chart>

- one repo for platform (called hydro-twin-platform) : this is the Helm/K8s maintenance

<repo chart>

## Terraform provisioning

Main architecture

`infra/`
`├── main.tf              # AWS / S3 / KMS / EKS`
`├── variables.tf`
`├── outputs.tf`
`└── kubernetes/`
    `├── namespaces.yaml`
    `├── resource-quota.yaml`
    `└── network-policy.yaml`



 terraform {
  required_version = ">= 1.6.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = var.aws_region
}

############################################
# KMS
############################################

resource "aws_kms_key" "geospatial_data" {
  description         = "Encryption key for geospatial platform data"
  enable_key_rotation = true

  tags = local.common_tags
}

resource "aws_kms_alias" "geospatial_data" {
  name          = "alias/${var.project_name}-data"
  target_key_id = aws_kms_key.geospatial_data.key_id
}

############################################
# S3 - Data lake
############################################

resource "aws_s3_bucket" "data_lake" {
  bucket = "${var.project_name}-${var.environment}-data"

  tags = local.common_tags
}

resource "aws_s3_bucket_versioning" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id

  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_s3_bucket_server_side_encryption_configuration" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm     = "aws:kms"
      kms_master_key_id = aws_kms_key.geospatial_data.arn
    }

    bucket_key_enabled = true
  }
}

resource "aws_s3_bucket_public_access_block" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id

  block_public_acls       = true
  block_public_policy     = true
  ignore_public_acls      = true
  restrict_public_buckets = true
}

############################################
# S3 lifecycle
############################################

resource "aws_s3_bucket_lifecycle_configuration" "data_lake" {
  bucket = aws_s3_bucket.data_lake.id

  rule {
    id     = "archive-old-raw-data"
    status = "Enabled"

    filter {
      prefix = "raw/"
    }

    transition {
      days          = 90
      storage_class = "STANDARD_IA"
    }

    transition {
      days          = 365
      storage_class = "GLACIER_IR"
    }
  }
}

############################################
# Network
############################################

module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "~> 5.0"

  name = "${var.project_name}-${var.environment}"

  cidr = "10.20.0.0/16"

  azs = [
    "${var.aws_region}a",
    "${var.aws_region}b",
    "${var.aws_region}c"
  ]

  private_subnets = [
    "10.20.1.0/24",
    "10.20.2.0/24",
    "10.20.3.0/24"
  ]

  public_subnets = [
    "10.20.101.0/24",
    "10.20.102.0/24",
    "10.20.103.0/24"
  ]

  enable_nat_gateway = true
  single_nat_gateway = true

  tags = local.common_tags
}

############################################
# EKS / Kubernetes
############################################

module "eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"

  cluster_name    = "${var.project_name}-${var.environment}"
  cluster_version = "1.30"

  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets

  enable_irsa = true

  eks_managed_node_groups = {

    general = {
      instance_types = ["m6i.large"]

      min_size     = 2
      desired_size = 2
      max_size     = 6

      labels = {
        workload = "general"
      }
    }

    data_processing = {
      instance_types = ["m6i.xlarge"]

      min_size     = 0
      desired_size = 1
      max_size     = 10

      labels = {
        workload = "data-processing"
      }

      taints = {
        dedicated = {
          key    = "workload"
          value  = "data-processing"
          effect = "NO_SCHEDULE"
        }
      }
    }
  }

  tags = local.common_tags
}

############################################
# IAM role for Spark jobs
############################################

resource "aws_iam_role" "spark" {
  name = "${var.project_name}-${var.environment}-spark"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"

    Statement = [{
      Effect = "Allow"

      Principal = {
        Service = "eks.amazonaws.com"
      }

      Action = "sts:AssumeRole"
    }]
  })

  tags = local.common_tags
}

resource "aws_iam_policy" "spark_s3" {
  name = "${var.project_name}-${var.environment}-spark-s3"

  policy = jsonencode({
    Version = "2012-10-17"

    Statement = [
      {
        Effect = "Allow"

        Action = [
          "s3:GetObject",
          "s3:PutObject",
          "s3:DeleteObject"
        ]

        Resource = "${aws_s3_bucket.data_lake.arn}/*"
      },
      {
        Effect = "Allow"

        Action = [
          "s3:ListBucket"
        ]

        Resource = aws_s3_bucket.data_lake.arn
      },
      {
        Effect = "Allow"

        Action = [
          "kms:Decrypt",
          "kms:Encrypt",
          "kms:GenerateDataKey"
        ]

        Resource = aws_kms_key.geospatial_data.arn
      }
    ]
  })
}

resource "aws_iam_role_policy_attachment" "spark_s3" {
  role       = aws_iam_role.spark.name
  policy_arn = aws_iam_policy.spark_s3.arn
}

############################################
# Tags
############################################

locals {
  common_tags = {
    Project     = var.project_name
    Environment = var.environment
    ManagedBy   = "Terraform"
  }
}

### Helm 