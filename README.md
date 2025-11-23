# 🌐 **AI E-Commerce Website with Price Negotiator Chatbot**

*A Django-based intelligent shopping platform with a real-time AI Negotiator powered by GROQ API.*

<img width="3168" height="1344" alt="Gemini_Generated_Image_uh7mn5uh7mn5uh7m" src="https://github.com/user-attachments/assets/ae93c66d-3155-4e3f-ac22-8e2b326a0e14" />

---

## 📄 **Project Description**

This project is a complete AI-powered E-Commerce platform built using **Python (Django Framework)** and integrated with a **GROQ-based AI Negotiator Chatbot**. The system allows customers to bargain product prices in real-time using intelligent negotiation logic while ensuring the admin-defined minimum profitable price is not violated.
The platform includes a **User Panel** for shopping and negotiation, and an **Admin Panel** for managing users, products, pricing limits, and transaction details.
It delivers an interactive and modern shopping experience through automated AI-driven price negotiation.

---

# 🚀 **Installation & Usage Guide**

Follow the steps carefully to set up and run the project on your system.

---

## **1️⃣ Install Python**

✔ Install **Python 3.11.9**
✔ Add Python to **Environment Variables**

---

## **2️⃣ Download the Project**

* Click the **Code → Download ZIP** option
* Extract the ZIP file anywhere on your system

---

## **3️⃣ Configure Environment Variables**

Navigate to:

```
Price-Negotiator-Chatbot-master/negotiator/chat/
```

Find or Create a file:

```
.env
```

Open it and add your GROQ API key:

```env
GROQ_API_KEY=your_api_key_here
```

👉 **Get your free GROQ API Key:**
[https://groq.com/](https://groq.com/)

---

## **4️⃣ Create Virtual Environment**

Open CMD/Terminal inside the **negotiator** folder:

```bash
pipenv install
pipenv shell
pip install python-dotenv
pip install groq
```

---

## **5️⃣ Run the Project**

```bash
cd negotiator
python manage.py runserver
```
<img width="700" height="127" alt="image" src="https://github.com/user-attachments/assets/57fcf232-917b-4c74-8c4a-1982d69d9bf6" />

## **6️⃣ Access the Website**

* **Main Website:**
  [http://127.0.0.1:8000/](http://127.0.0.1:8000/)

* **Admin Panel:**
  [http://127.0.0.1:8000/admin/](http://127.0.0.1:8000/admin/)

* **Project is LIve on below link:**
  [http://https://afrasiyab.pythonanywhere.com](http://https://afrasiyab.pythonanywhere.com/)

---

## **7️⃣ Default Admin Login**

```text
Username: admin
Password: itskhan123
```

Create new users and products from the admin panel.

---

### **1️⃣ Homepage Screenshot**

<img width="1838" height="923" alt="image" src="https://github.com/user-attachments/assets/866d37e2-f33e-4f79-87dc-691b0ff7a348" />

---

### **2️⃣ AI Price Negotiator Chatbot Screen**

<img width="1910" height="933" alt="image" src="https://github.com/user-attachments/assets/55ed6c4f-86be-472e-8762-4fa253f84a17" />

---

### **3️⃣ Admin Panel Dashboard**

<img width="1140" height="671" alt="image" src="https://github.com/user-attachments/assets/262e3d87-4e19-43e3-9e4a-8a709dd5c341" />

---


### System Architecture Diagram

<img width="2816" height="1536" alt="Gemini_Generated_Image_gi698qgi698qgi69" src="https://github.com/user-attachments/assets/6fda93da-ed9c-4456-a1dd-2c9e7e2bf7e8" />

# 🧩 **Project Features**

<details>
<summary><b>Click to Expand Features</b></summary>

### ✔ User Panel

* Product browsing
* Add to cart
* Choose: **Pay Now** or **Negotiate Price**
* Real-time AI negotiation
* Auto-order placement after successful deal

### ✔ Admin Panel

* Add/Edit/Delete Products
* Set Listed Price + Minimum Profitable Price
* Manage Users
* Track Negotiations & Orders

### ✔ AI Chatbot

* GROQ API-powered
* Smart negotiation logic
* Price stays above minimum threshold

</details>

---

# 📘 **How It Works (Technical Overview)**

<details>
<summary><b>Click to Expand</b></summary>

### 🔹 Django handles authentication, cart logic, and UI

### 🔹 Products contain:

* Listed Price
* Minimum Profitable Price

### 🔹 Chatbot negotiation flow:

1. User offers a price
2. AI checks minimum rules
3. AI counters or accepts
4. Final deal auto-places the order

### 🔹 GROQ API provides:

* Fast inference
* Cheap model usage
* Intelligent negotiation messages

</details>

---

# 🚀 **Future Enhancements**

* Multi-agent negotiation modes
* Analytics dashboard for admin
* Dynamic pricing ML model
* Payment gateway integration
* Voice negotiation AI
* Mobile app version

---

# 🤝 **Contributing**

Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Commit changes
4. Open a Pull Request

---

# 📜 **License**

This project is licensed under the **MIT License**.

---

# ⭐ **Support the Project**

If you find this project useful, consider giving it a **star ⭐ on GitHub**!

