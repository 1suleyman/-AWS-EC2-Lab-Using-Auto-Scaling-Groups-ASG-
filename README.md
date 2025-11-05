# ⚙️ AWS EC2 Lab – Using Auto Scaling Groups (ASG)

In this lab, I learned how to **create an Auto Scaling Group (ASG)** using a **Terraform-based EC2 Launch Template**.
I explored how **horizontal scaling** works for **stateless applications**, configured scaling policies based on **CPU utilization**, and verified the automatic creation of EC2 instances in response to capacity settings.

---

## 📋 Lab Overview

**Goal:**

* Understand and deploy an **Auto Scaling Group (ASG)**
* Use a **Terraform launch template** to automate EC2 configurations
* Configure **scaling policies** for automatic adjustment of instance count
* Understand the difference between **stateful** and **stateless** applications

**Learning Outcomes:**

* Learn how ASG automatically adds/removes instances to match demand
* Understand horizontal scaling vs. vertical scaling
* Configure scaling thresholds using **target tracking** policies
* Apply Terraform to create supporting infrastructure (security groups + templates)

---

## 🛠 Step-by-Step Journey

### Step 1 – Log In & Set Region

Used credentials to access the **AWS Management Console** and confirmed the region is **us-east-1** (N. Virginia).
✅ Environment verified.

---

### Step 2 – Navigate to the Terraform Setup Directory

In the AWS lab terminal:

```bash
cd /app/terraform_files
ls
```

Output shows two files:

* `init.sh`
* `main.tf`

✅ Terraform files located.

---

### Step 3 – Initialize & Apply Terraform

Run the following commands:

```bash
terraform init
terraform apply -auto-approve
```

Terraform automatically created:

* A **Security Group**
* An **EC2 Launch Template**

✅ Infrastructure foundation successfully deployed.

---

### Step 4 – Theory: Stateless vs Stateful

* **Stateless application:** Does **not** store client session or user data locally; relies on external storage or caches (e.g., S3, RDS, DynamoDB).
* **Stateful application:** Stores session data or user state locally on the instance.

✅ Confirmed that stateless apps can mimic stateful behavior via backend storage — **True**.

---

### Step 5 – Theory: Scaling Type

AWS EC2 Auto Scaling uses **Horizontal Scaling** → adding/removing **multiple instances** instead of resizing one.

✅ Answer: Horizontal Scaling.

---

### Step 6 – Theory: Ideal Use Case

Auto Scaling is best suited for **stateless applications**, since they can safely replicate across multiple instances without losing data.

✅ Answer: Stateless applications.

---

### Step 7 – Create Auto Scaling Group (ASG)

1. Navigate to **EC2 → Auto Scaling Groups → Create Auto Scaling Group**
2. Configure settings:

| Setting               | Value        |
| --------------------- | ------------ |
| **ASG Name**          | `kk-launch`  |
| **Launch Template**   | `kk-launch`  |
| **VPC**               | Default      |
| **Availability Zone** | `us-east-1a` |

3. **Group Size & Scaling Policy:**

| Parameter        | Value                   |
| ---------------- | ----------------------- |
| Minimum capacity | 2                       |
| Maximum capacity | 3                       |
| Desired capacity | 2                       |
| Scaling policy   | Target tracking         |
| Metric           | Average CPU utilization |
| Target value     | 70%                     |

4. **Tags:**

   ```
   Key: service
   Value: echo
   ```

✅ Auto Scaling Group created successfully.

---

### Step 8 – Verify ASG Instances

Navigated to **EC2 → Instances**
Two instances were automatically launched with the name **kk-launch**.
Both were healthy and running as expected.

✅ Verified ASG launched instances successfully.

---

### Step 9 – Theory: Reliable Scaling Metric

The **CPU utilization** metric is typically the most reliable for dynamic scaling decisions in web or compute-heavy applications.

✅ Answer: CPU metric.

---

## 🏁 End of Lab

### ✅ Key Actions Summary

| Task                         | Command / Action                        |
| ---------------------------- | --------------------------------------- |
| Navigate to Terraform folder | `cd /app/terraform_files`               |
| Initialize Terraform         | `terraform init`                        |
| Apply Terraform config       | `terraform apply -auto-approve`         |
| Create ASG                   | Console → Auto Scaling Groups → Create  |
| Scaling metric               | Target tracking: CPU = 70%              |
| Verify                       | Two EC2 instances created automatically |

---

### 💡 Notes / Tips

* **Horizontal scaling** increases or decreases the number of instances → ideal for load balancing.
* **Stateless applications** are perfect for ASGs since any instance can handle any request.
* **CPU Utilization** is the most common and effective metric for autoscaling.
* **Terraform** is often used to automate ASG setup in production environments.
* Auto Scaling helps maintain performance while minimizing cost by scaling down during low traffic.

---

### ✅ References

* [AWS Auto Scaling Groups](https://docs.aws.amazon.com/autoscaling/ec2/userguide/AutoScalingGroup.html)
* [Terraform AWS ASG Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group)
* [EC2 Launch Templates](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-launch-templates.html)
* [AWS Scaling Policies Overview](https://docs.aws.amazon.com/autoscaling/ec2/userguide/as-scale-based-on-demand.html)
