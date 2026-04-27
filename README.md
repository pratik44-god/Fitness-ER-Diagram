<<<<<<< HEAD
# 🏋️ Fitness Coaching Platform - ER Diagram

## 📌 Overview

This project represents the database design for an online fitness coaching platform.
The system allows coaches (trainers) and owners to manage clients, subscription plans, sessions, check-ins, and progress reports.

---

## 🧩 Entities

### 👤 Owner

* Manages trainers and subscription plans
* Fields:

  * id (PK)
  * name
  * email
  * password

---

### 🧑‍🏫 Trainer

* Works under an owner
* Trains multiple clients
* Fields:

  * id (PK)
  * owner_id (FK)
  * name
  * email
  * phone
  * specialization

---

### 🙋 Client

* Enrolled under a trainer and owner
* Can subscribe to plans
* Fields:

  * id (PK)
  * owner_id (FK)
  * trainer_id (FK)
  * subscriptionPlan_id (FK)
  * name
  * email
  * phone

---

### 📦 SubscriptionPlan

* Created by owner
* Purchased by clients
* Fields:

  * id (PK)
  * owner_id (FK)
  * name
  * price
  * duration
  * description

---

### 📝 CheckIns

* Regular updates submitted by clients
* Used by trainers to track progress
* Fields:

  * id (PK)
  * client_id (FK)
  * trainer_id (FK)

---

### 📊 ReportCard

* Detailed performance report of a client
* Managed by trainer
* Fields:

  * id (PK)
  * client_id (FK)
  * trainer_id (FK)
  * name
  * details

---

### 📅 Session

* Training sessions between trainer and client
* Fields:

  * id (PK)
  * user_id (FK)
  * trainer_id (FK)
  * start_at
  * end_time
  * description

---

## 🔗 Relationships

* One Owner → Many Trainers
* One Owner → Many Subscription Plans
* One Trainer → Many Clients
* One Client → One Subscription Plan
* One Client → Many CheckIns
* One Client → Many Sessions
* One Trainer → Many Sessions
* One Trainer → Many ReportCards

---

## 🖼️ ER Diagram

![ER Diagram](./er-diagram.png)

---

## 🚀 Future Improvements

* Add authentication system
* Add payment tracking
* Add progress analytics
* Normalize session-user relationship

---

## 📌 Notes

This ER diagram is designed for learning and initial system design.
It can be extended further based on real-world requirements.
=======
