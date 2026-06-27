# 🎓 Scholarship Form Management System

A full-stack web application that allows students to submit scholarship applications securely. The system validates user data, uploads profile images, performs server-side verification, and includes robust exception handling for reliable application processing.

---

## 📌 Features

### Frontend
- Responsive Scholarship Application Form
- Client-side form validation
- Profile image upload
- User-friendly interface
- Real-time input validation using JavaScript

### Backend
- REST API built with Node.js and Express.js
- Handles form submissions
- Image upload functionality using Multer
- Server-side data validation
- Exception and error handling
- Stores uploaded images securely
- JSON responses for success and failure cases

### Validation
- Required field validation
- Email format verification
- Phone number validation
- Empty input detection
- File upload validation
- Invalid request handling

### Exception Handling
- Missing required fields
- Invalid image uploads
- Server errors
- File upload errors
- Invalid routes (404)
- Internal Server Error (500)

---

# 🛠️ Technologies Used

## Frontend
- HTML5
- CSS3
- JavaScript (Vanilla JS)

## Backend
- Node.js
- Express.js
- Multer
- CORS
- Body Parser

---

# 📂 Project Structure

```
Scholarship Form/
│
├── client/
│   ├── assets/
│   ├── index.html
│   ├── script.js
│   └── style.css
│
├── server/
│   ├── node_modules/
│   ├── uploads/
│   ├── package.json
│   ├── package-lock.json
│   └── server.js
│
├── package.json
├── vercel.json
└── README.md
```

---

# ⚙️ Installation

## Clone the Repository

```bash
git clone https://github.com/yourusername/Scholarship_Form.git
```

Move into the project directory

```bash
cd Scholarship_Form
```

---

# Install Dependencies

Move to the server folder

```bash
cd server
```

Install packages

```bash
npm install
```

---

# ▶️ Run the Server

```bash
npm start
```

or

```bash
node server.js
```

The server will start on:

```
http://localhost:3000
```

*(Update the port if your application uses a different one.)*

---

# 🌐 Open the Frontend

Open

```
client/index.html
```

in your browser.

Or use **Live Server** extension in VS Code.

---

# 📥 Form Workflow

1. User opens the scholarship form.
2. Fills personal information.
3. Uploads profile picture.
4. Client-side validation runs.
5. Data is sent to the backend.
6. Backend validates all received data.
7. Image is uploaded to the server.
8. Success or error response is returned.
9. Appropriate message is displayed to the user.

---

# 📤 API Endpoint

## Submit Scholarship Form

**POST**

```
/submit
```

### Request Body

| Field | Type |
|---------|------|
| Name | String |
| Email | String |
| Phone | String |
| CNIC | String |
| University | String |
| Department | String |
| Semester | Number |
| CGPA | Number |
| Image | File |

---

# 📸 Image Upload

Uploaded images are stored inside:

```
server/uploads/
```

Supported formats

- JPG
- JPEG
- PNG

---

# ✔ Validation Rules

The application validates:

- Required fields
- Email format
- Phone number
- CNIC
- Image file
- Empty values
- Invalid requests

Both frontend and backend validations are implemented for better security.

---

# 🚨 Error Handling

The project handles:

- Missing form fields
- Invalid email
- Invalid phone number
- Unsupported image format
- Upload failures
- Server exceptions
- Route not found
- Internal server errors

Example Response

```json
{
  "success": false,
  "message": "Email is required."
}
```

---

# 📦 Dependencies

Main packages used:

- express
- multer
- cors
- body-parser

Install manually if needed:

```bash
npm install express multer cors body-parser
```

---

# 🔒 Security

- Server-side validation
- Client-side validation
- File type verification
- Exception handling
- Controlled upload directory

---

# 🚀 Future Improvements

- Database integration (MongoDB/MySQL)
- Authentication
- Admin Dashboard
- Scholarship status tracking
- Email notifications
- PDF generation
- Cloud image storage
- JWT Authentication

---

# 📸 Screenshots

Add screenshots of:

- Home Page
- Scholarship Form
- Successful Submission
- Validation Errors
- Uploaded Images

Example

```
screenshots/
    home.png
    form.png
    success.png
```

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Added new feature"
```

4. Push

```bash
git push origin feature-name
```

5. Open a Pull Request

---

# 👨‍💻 Author

**Abdul Manan**

GitHub:
https://github.com/abdulmanan-213

---

# ⭐ Support

If you found this project helpful, please give it a ⭐ on GitHub.
