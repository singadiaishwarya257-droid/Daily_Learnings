# Cloud Computing — Structured Notes

## Topic 1 — Introduction: What is Cloud Computing?

### Definition

Cloud Computing is the delivery of computing services such as servers, storage, databases, networking, and software over the internet.

### Simple explanation

Instead of storing everything on our own computer, we use remote computing resources through the internet.

**Example:** A photo uploaded to Google Drive is stored in cloud storage. It can be opened from a laptop, mobile phone, or another computer after signing in.

### Key points

- Computing resources are delivered over the internet.
- Users do not need to manage all physical hardware.
- Services can be accessed from different devices.
- Cloud Computing includes storage, servers, databases, networking, and software.

### What I learned

Cloud Computing means using remote computing services through the internet instead of depending only on a local device.

---

## Topic 2 — Purpose: Why Was Cloud Computing Introduced?

### Definition

Cloud Computing was introduced to provide flexible, scalable, cost-effective, and easily accessible computing resources.

### Simple explanation

Before cloud computing, companies had to buy, maintain, cool, and repair physical servers and storage devices.

Cloud computing allows a company to:

- Use resources only when needed.
- Increase resources during high traffic.
- Reduce resources when demand decreases.
- Avoid buying large hardware for the highest possible traffic.

### Real-world example

An online shopping website may receive few visitors on normal days but thousands of visitors during a festival sale. Cloud resources can scale to handle the increased traffic.

### What I learned

Cloud Computing helps organizations become more flexible, scalable, and cost-effective.

---

## Topic 3 — Working Principle: How Does Cloud Computing Work?

### Definition

Cloud Computing works by connecting users to remote computing resources through the internet.

### Step-by-step working flow

1. **User or client:** The user selects a file or sends a request.
2. **Internet:** The request and data travel through the network.
3. **Cloud server:** The server receives and processes the request.
4. **Authentication and validation:** The system checks login, permissions, and request validity.
5. **Cloud storage or database:** The required data is stored or retrieved.
6. **Response:** The result is sent back to the user's device.

### Example: Opening a file in Google Drive

```text
Mobile/Laptop
    -> Select file
    -> Internet
    -> Cloud server
    -> Check permissions
    -> Retrieve file from storage
    -> Send file back to the device
```

### What I learned

The user's device sends a request, and remote cloud infrastructure processes it, manages the data, and returns the result.

---

## Topic 4 — Architecture: Cloud Computing Architecture

### Definition

Cloud Computing Architecture is the structure of components that work together to provide cloud services.

### Main parts

#### 1. Front End

- User interface.
- Examples: browser, mobile application, or computer.
- It is the part the user sees and interacts with.

#### 2. Back End

- Cloud servers, databases, storage, networking, and security.
- It performs processing and manages data.

#### 3. Internet

- Connects the front end and back end.
- Transfers requests and responses.

### Simple architecture flow

```text
User Interface (Front End)
        |
        v
Internet / Network
        |
        v
Cloud Servers and Applications
        |
        +--> Database
        +--> Cloud Storage
        +--> Security and Management
```

### What I learned

Cloud architecture has a front end for user interaction and a back end for processing, storage, database management, and security.

---

## Topic 5 — Components of Cloud Computing

### Definition

Cloud Computing consists of several components that work together to deliver cloud services.

### Important components

| Component | Purpose |
|---|---|
| Servers | Process requests and run applications |
| Storage | Store files, images, documents, and backups |
| Database | Store and manage organized application records |
| Networking | Connect users, applications, servers, and cloud resources |
| Virtualization | Create virtual servers and resources from physical hardware |
| Security | Protect data and control user access |

### Example: Online shopping application

- **Servers:** Process orders.
- **Database:** Store customer, product, and order details.
- **Storage:** Store product images and invoices.
- **Networking:** Connect all application components.
- **Security:** Protect accounts and payment information.

### What I learned

Cloud services are created by combining compute, storage, database, network, virtualization, and security components.

---

## Topic 6 — Data Connection in Cloud Computing

### Definition

Cloud Computing stores, processes, transfers, manages, and analyses different types of data through cloud infrastructure.

### Data lifecycle

```text
CREATE -> COLLECT -> PROCESS -> STORE -> TRANSFER -> SECURE -> ANALYSE -> USE
```

### Example: Online shopping

| Data | Where it is used |
|---|---|
| Customer details | Stored in a database |
| Product details | Stored in a database or application records |
| Product images | Stored in cloud storage |
| Order details | Processed by servers and saved in a database |
| Payment information | Transferred securely |
| User activity | Analysed to understand shopping patterns |

### Important distinction

- **Storage:** Keeps files for future access.
- **Database:** Organizes application records such as customer details and orders.
- **Processing:** Uses servers to perform calculations and application tasks.
- **Analysis:** Examines data to find patterns and useful insights.

### What I learned

Cloud Computing is not only about storing files. It also processes, transfers, protects, and analyses data.

---

## Topic 7 — Technology Stack

### Definition

A cloud technology stack includes platforms, programming languages, databases, and tools used to build, deploy, and manage cloud applications.

### Important cloud platforms

| Platform | Use |
|---|---|
| Amazon Web Services (AWS) | Computing, storage, databases, and networking |
| Microsoft Azure | Cloud infrastructure and application services |
| Google Cloud | Cloud services, data analytics, and AI tools |

### Common technologies

| Category | Examples |
|---|---|
| Programming languages | Python, Java, JavaScript |
| Containers | Docker |
| Container management | Kubernetes |
| Databases | MySQL, MongoDB |
| Monitoring | CloudWatch, Azure Monitor |

### Simple explanation

Different technologies work together:

- Developers write application code.
- Databases manage records.
- Containers package applications.
- Kubernetes manages containers.
- Cloud platforms provide the required infrastructure.

### What I learned

A cloud application depends on multiple tools working together, not on one programming language or platform.

---

## Topic 8 — Integration with Other Technologies

### Definition

Cloud Computing integrates with other technologies to provide advanced digital services.

### Important integrations

| Technology | How it connects with Cloud Computing |
|---|---|
| AI and Machine Learning | Cloud provides computing power to train and run models |
| IoT | Cloud receives and processes data from connected devices |
| APIs | Applications exchange data and services |
| DevOps | Cloud supports automated build, test, and deployment |
| Cybersecurity | Authentication, encryption, and access control protect data |
| Big Data | Cloud processes and stores large amounts of data |

### Example: Smart security camera

```text
Camera records video
    -> Video data sent to cloud
    -> Cloud stores and processes data
    -> AI identifies unusual activity
    -> Alert is sent to the user
```

### What I learned

Cloud Computing connects with AI, IoT, APIs, DevOps, cybersecurity, and big-data technologies to create complete digital solutions.

---

## Topic 9 — Real-World Usage of Cloud Computing

### Definition

Cloud Computing is used in different industries to store information, run applications, process data, and provide digital services.

### 1. E-commerce

**Example:** Amazon

**Data involved**

- Customer details
- Product information
- Shopping cart details
- Order information
- Payment transaction information

**Data flow**

```text
Customer searches for a product
    -> Application processes the request
    -> Database provides product and order information
    -> Server processes the order
    -> Storage keeps images and invoices
    -> Customer receives confirmation and tracking
```

**Why cloud is useful:** It supports scalability during high shopping traffic.

### 2. Banking

**Data involved**

- Account details
- Account balances
- Transaction records
- Beneficiary information
- Login and authentication information

**Data flow**

```text
Customer starts a transfer
    -> Identity is verified
    -> Transaction details are validated
    -> Transaction is processed
    -> Records are updated
    -> Confirmation is sent
```

**Why security is important:** Banking applications handle sensitive financial data. Access control, encryption, monitoring, and compliance are required.

### 3. Healthcare

**Data involved**

- Patient details
- Appointment information
- Medical reports
- Laboratory results
- Medical images
- Prescription records

**Data flow**

```text
Patient information is registered
    -> Appointment and medical details are collected
    -> Authorized systems store the records
    -> Doctors retrieve relevant information
    -> Reports are shared with authorized professionals
```

**Why cloud is useful:** Authorized staff can access digital records across locations, while backup and availability can be supported.

### Industry comparison

| Area | E-commerce | Banking | Healthcare |
|---|---|---|---|
| Main data | Orders and products | Transactions | Patient records |
| Processing | Order processing | Transaction processing | Medical record management |
| Storage | Product and order records | Financial records | Medical records and reports |
| Main concern | Availability | Security and compliance | Privacy and security |

### What I learned

Every industry manages data differently, but cloud services commonly provide compute, database, storage, networking, and security.

---

## Topic 10 — Practical Demonstration: Google Drive

### Objective

Understand how data moves from a computer to cloud storage and how it can be accessed later.

### Requirements

- A laptop or computer
- Internet connection
- A web browser
- A Google account
- A small test file, such as `CloudDemo.txt`

> Use a test file. Do not upload private documents or personal information.

### Practical steps

1. Open Google Drive and sign in.
2. Create `CloudDemo.txt`.
3. Add a simple message and save it.
4. Click **New -> File upload**.
5. Select `CloudDemo.txt`.
6. Wait for the upload to finish.
7. Open or download the file to verify that it is available.
8. Share it with a trusted person using Viewer, Commenter, or Editor permission.

### Data flow

```text
Your computer
    -> Select CloudDemo.txt
    -> HTTPS / Internet
    -> Google Cloud service
    -> Check account and permissions
    -> Store file in cloud storage
    -> Retrieve file when requested
    -> Send file back to the device
```

### Upload vs download

| Action | Meaning |
|---|---|
| Upload | Send data from your device to a remote service |
| Download | Receive data from a remote service to your device |

### Cloud storage vs local storage

| Local storage | Cloud storage |
|---|---|
| File is stored on your computer | File is stored in cloud infrastructure |
| Usually accessed from that device | Accessed across devices after signing in |
| Depends on the local device | Depends on internet and service availability |

### What I learned

- Uploading sends data to cloud storage.
- Authentication verifies the user's identity.
- HTTPS protects data during transfer.
- Cloud storage allows access from multiple devices.
- Sharing permissions control who can view, comment, or edit.
- Cloud storage and a database serve different purposes: files versus organized application records.

---

## Overall Learning Summary

Cloud Computing provides the infrastructure and technologies required to:

- Create and collect data.
- Process data using servers.
- Store files in cloud storage.
- Manage records in databases.
- Transfer data through networks.
- Protect data using authentication, encryption, and access control.
- Analyse data to produce useful insights.
- Deliver applications and services to users.

**Main idea:** Cloud Computing is not only about storing files online. It is a complete environment for managing data and delivering reliable digital services.