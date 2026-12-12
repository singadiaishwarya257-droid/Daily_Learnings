# API: Beginner-Friendly Notes

## Complete Question List

1. What is an API?
2. What is an API Gateway?
3. What are API Gateway service providers?
4. Why are APIs used?
5. What are the advantages and disadvantages of APIs?
6. Which programming languages are used to create APIs?
7. How do we test APIs?
8. What tools are used to test APIs?
9. What is API versioning?
10. What is RBAC? Why is it important?
11. What is API security?
12. What is API performance?
13. What are API URL, Headers, Parameters, Body, Status Codes and Response?
14. List 10 APIs from different business sectors.

## 1. What is an API?

**API** stands for **Application Programming Interface**.

An API allows two applications to communicate and exchange information.

**Simple answer:**  
An API is a way for applications to communicate and share information.

**Everyday example: Food delivery**

1. You select a pizza.
2. You click **Order**.
3. The application sends the order to the server.
4. The server processes the order.
5. The application receives an order confirmation.

**Easy understanding:**  
An API works like a messenger between two applications.

**Kannada:**  
API ಎಂದರೆ ಎರಡು applications ನಡುವೆ ಮಾಹಿತಿಯನ್ನು ಕಳುಹಿಸಲು ಮತ್ತು ಸ್ವೀಕರಿಸಲು ಸಹಾಯ ಮಾಡುವ ವ್ಯವಸ್ಥೆ.

---

## 2. What is an API Gateway?

An **API Gateway** is the main entry point that receives client requests and sends them to the correct service.

**Everyday example: College entrance**

The college entrance security guard directs:

- Students to the student section
- Teachers to the staff section
- Visitors to the reception

**Shopping application example**

An API Gateway handles requests for:

- Login
- Product information
- Payments
- Orders

**Simple answer:**  
An API Gateway is a main entry point that receives requests and sends them to the correct service.

**Kannada:**  
API Gateway ಒಂದು ಮುಖ್ಯ ಪ್ರವೇಶ ದ್ವಾರದಂತೆ ಕೆಲಸ ಮಾಡುತ್ತದೆ.

---

## 3. What are API Gateway service providers?

An API Gateway provider is a company that provides API Gateway software or cloud services.

| Company | API Gateway Service |
|---|---|
| Amazon | Amazon API Gateway |
| Google | Apigee |
| Microsoft | Azure API Management |
| Kong | Kong Gateway |
| IBM | IBM API Connect |

**Simple answer:**  
Amazon, Google, Microsoft, Kong and IBM provide API Gateway services.

---

## 4. Why are APIs used?

APIs allow applications to use existing services instead of building everything again.

**Example: College application**

- Google Maps API for maps
- Payment API for online payments
- Email API for sending emails
- Messaging API for notifications

### Benefits

- Connect applications
- Share information
- Save development time
- Reuse existing services
- Add useful features quickly
- Integrate different platforms

**Kannada:**  
ಹೊಸದಾಗಿ ಎಲ್ಲವನ್ನೂ develop ಮಾಡದೆ ಈಗಾಗಲೇ ಇರುವ services ಬಳಸಲು API ಸಹಾಯ ಮಾಡುತ್ತದೆ.

---

## 5. What are the advantages and disadvantages of APIs?

| Advantages | Disadvantages |
|---|---|
| Saves development time | Requires internet in many cases |
| Makes data sharing easier | API may fail |
| Connects applications | Security risks may occur |
| Reuses existing services | Some APIs are paid |
| Supports easy integration | Service changes may affect applications |

**Example**

An application uses a payment API instead of creating its own payment system.

- **Benefit:** Development is faster.
- **Problem:** If the payment provider stops working, payments in the application may also stop.

**Kannada:**  
API ಬಳಸುವುದರಿಂದ ಸಮಯ ಉಳಿಯುತ್ತದೆ. ಆದರೆ API ಕೆಲಸ ಮಾಡದಿದ್ದರೆ ಅದನ್ನು ಬಳಸುವ application ಮೇಲೂ ಪರಿಣಾಮ ಬೀರುತ್ತದೆ.

---

## 6. Which programming languages are used to create APIs?

API is not a programming language. It can be developed using many languages.

| Language | Technology |
|---|---|
| Python | Flask, FastAPI |
| JavaScript | Node.js, Express.js |
| Java | Spring Boot |
| PHP | Laravel |
| C# | ASP.NET Core |
| Go | Gin |

### Python Example

```python
from flask import Flask, jsonify

app = Flask(__name__)

@app.route("/student")
def student():
    return jsonify({
        "name": "Aishwarya",
        "course": "BCA"
    })

app.run()
```

Visiting `/student` returns student information in JSON format.

**Kannada:**  
API ರಚಿಸಲು Python, Java, JavaScript ಮತ್ತು ಇತರೆ languages ಬಳಸಬಹುದು.

---

## 7. How do we test APIs?

**API testing** means checking whether an API works correctly.

### Login API Example

When testing a login API, check:

- Valid username and password are accepted
- Invalid details are rejected
- Correct success or error message is returned
- Data is protected
- Request and response are fast and accurate

**Simple answer:**  
API testing means sending requests and checking the responses.

**Kannada:**  
API ಸರಿಯಾಗಿ ಕೆಲಸ ಮಾಡುತ್ತಿದೆಯೇ ಎಂದು ಪರೀಕ್ಷಿಸುವುದೇ API Testing.

---

## 8. What tools are used to test APIs?

| Tool | Use |
|---|---|
| Postman | Send requests and inspect responses |
| Swagger | View, understand and test API documentation |
| JMeter | Performance testing and load testing |
| SoapUI | Test REST and SOAP APIs |
| Katalon Studio | Automated API testing |

**Recommendation:**  
Beginners should start with **Postman**.

---

## 9. What is API versioning?

**API versioning** means maintaining separate API versions when changes are made.

**Example**

### Version 1

- Student name
- Student age

### Version 2

- Student name
- Student age
- Student email
- Student phone number

```text
/api/v1/students
/api/v2/students
```

### Advantages

- Old applications continue working
- New features can be added
- Changes are easier to manage

### Disadvantages

- Old and new versions must be maintained
- More testing is required
- Maintenance becomes difficult

**Kannada:**  
API ಯಲ್ಲಿ ಬದಲಾವಣೆ ಮಾಡಿದಾಗ ಹಳೆಯ ಮತ್ತು ಹೊಸ versions ಅನ್ನು ನಿರ್ವಹಿಸುವುದೇ API Versioning.

---

## 10. What is RBAC? Why is it important?

**RBAC** gives permissions based on a user's role.

### College Application Example

| Role | Permissions |
|---|---|
| Admin | Add, update and delete student details |
| Teacher | View students and update marks |
| Student | View their own marks and attendance |

**Why is RBAC important?**

Students should not be allowed to change their own marks. RBAC prevents unauthorized actions and protects data.

**Simple answer:**  
RBAC gives different permissions to users based on their roles.

**Kannada:**  
User ಅವರ role ಆಧಾರದ ಮೇಲೆ access ಮತ್ತು permissions ನೀಡುವುದೇ RBAC.

---

## 11. What is API security?

**API security** protects an API and its data from unauthorized access.

**Example: Banking application**

The application should verify the user's identity before showing account information.

### Common Security Methods

- Password protection
- Authentication
- Authorization
- HTTPS
- Access tokens
- API keys

**Simple answer:**  
API security protects applications and user information from unauthorized access.

**Kannada:**  
ಅನಧಿಕೃತ ವ್ಯಕ್ತಿಗಳು API ಮೂಲಕ data ಪಡೆಯದಂತೆ ರಕ್ಷಿಸುವುದೇ API Security.

---

## 12. What is API performance?

**API performance** describes how quickly and efficiently an API works.

### Important Measures

- **Response time:** How quickly the API responds
- **Speed:** How fast the request is processed
- **Throughput:** How many requests the API can handle
- **Availability:** Whether the API works when users need it
- **Scalability:** Whether the API can handle increased traffic

**Example**

If a shopping application displays a product:

- In 1 second: Better performance
- In 10 seconds: Poor performance

**Kannada:**  
API ಎಷ್ಟು ಬೇಗ ಕೆಲಸ ಮಾಡುತ್ತದೆ ಎಂಬುದೇ API Performance.

---

## 13. What are API URL, Headers, Parameters, Body, Status Codes and Response?

### API URL

The API URL is the address where a request is sent.

```text
https://college.com/students
```

**Kannada:** API address.

### Headers

Headers provide additional information to the server.

```text
Content-Type: application/json
```

This header tells the server that JSON data is being sent.

**Kannada:** Request ಜೊತೆಗೆ ಕಳುಹಿಸುವ ಹೆಚ್ಚುವರಿ ಮಾಹಿತಿ.

### Parameters

Parameters filter or select required data.

```text
/students?course=BCA
```

This request asks for BCA students.

**Kannada:** ನಮಗೆ ಬೇಕಾದ data ಆಯ್ಕೆ ಮಾಡಲು ಬಳಸುವ values.

### Request Body

The body contains the main data sent to the server.

```json
{
  "name": "Aishwarya",
  "course": "BCA"
}
```

**Kannada:** Server ಗೆ ಕಳುಹಿಸುವ ಮುಖ್ಯ ಮಾಹಿತಿ.

### Status Codes

| Status Code | Meaning |
|---|---|
| 200 | Success |
| 201 | New data created |
| 400 | Invalid request |
| 401 | Authentication required or invalid credentials |
| 403 | Permission denied |
| 404 | Data or resource not found |
| 500 | Server problem |

**Kannada:** Request ಯಶಸ್ವಿಯಾಗಿದೆಯೇ ಅಥವಾ error ಆಗಿದೆಯೇ ಎಂದು ತಿಳಿಸುವ number.

### Response

The response is the result returned by the server.

```json
{
  "message": "Student added successfully"
}
```

**Kannada:** Server ನಿಂದ ನಮಗೆ ಹಿಂದಿರುಗುವ ಮಾಹಿತಿ.

### Complete Request Flow

```text
Client/Application
        |
        | URL + Headers + Parameters + Body
        v
       Server
        |
        | Status Code + Response Data
        v
Client receives the result
```

---

## 14. List 10 APIs from different business sectors

| API | Sector | Example |
|---|---|---|
| Google Maps API | Travel | Find a route |
| Stripe API | Payments | Accept online payments |
| OpenWeather API | Weather | Check temperature |
| YouTube API | Entertainment | Get video details |
| Spotify API | Music | Get song or artist details |
| PayPal API | Finance | Send online payments |
| Twilio API | Communication | Send OTP messages |
| Google Translation API | Language | Translate text |
| GitHub API | Software development | Get repository details |
| Firebase APIs | Application development | Login and registration |

These APIs can support websites and applications on Android, iOS, Windows and tablets. The API provider decides which platforms and features are supported.

### Do these APIs work on different devices?

Yes. Many APIs can be used by different types of applications, including:

- Android mobile applications
- iPhone applications (iOS)
- Windows applications
- Websites
- Tablets

For example, Google Maps can be integrated into a website, Android application or iPhone application.

The API provider decides which platforms and features are supported.

---

# Beginner API Quiz

### 1. What is the main purpose of an API?

- [ ] To design a website
- [ ] To allow applications to communicate
- [ ] To create computer hardware

**Answer:** To allow applications to communicate

### 2. Which tool is commonly used for API testing?

- [ ] MS Word
- [ ] Paint
- [ ] Postman

**Answer:** Postman

### 3. What does RBAC mean?

- [ ] Running Backend Application Code
- [ ] Role-Based Access Control
- [ ] Remote Browser Access Control

**Answer:** Role-Based Access Control

### 4. What does GET do?

- [ ] Deletes data
- [ ] Reads data
- [ ] Creates data

**Answer:** Reads data

### 5. What does status code 404 mean?

- [ ] Success
- [ ] Created
- [ ] Not found

**Answer:** Not found
