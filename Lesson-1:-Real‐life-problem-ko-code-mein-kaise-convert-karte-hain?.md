## **Step 1 — Problem samjho**
Maan lo ek shop owner ki online shop hai. Customer 2 products order karta hai.

<img width="762" height="299" alt="image" src="https://github.com/user-attachments/assets/cb708e31-7088-4a8a-bfc7-9ab2b2d7146d" />

Shop owner ko system se ye kaam karwane hain:
1. Customer order place kare.
2. System check kare ki products available hain.
3. Total amount calculate ho.
4. Order database mein save ho.
5. Customer ko order confirmation mile.
Abhi ye simple business problem hai. Lekin ise implement karne ke liye humein kai concepts ki zaroorat hogi.
## Step 2 — Application ke parts samjho

<img width="766" height="396" alt="image" src="https://github.com/user-attachments/assets/d0af2eaf-cc2e-4ac4-9e0e-6a75a7b25f49" />

Ye hamare application ka initial flow hai.
- MVC: Jab server browser ke liye HTML page generate karta hai.
- Web API: Jab server JSON data return karta hai, jise frontend ya doosri applications use kar sakti hain.
- Entity Framework Core (EF Core): C# objects ko database ke saath map karne aur data access karne mein help karta hai.
- Service layer: Business rules rakhti hai, jaise order ka total calculate karna.
- SQL Server: Products aur orders ko persist karta hai.
Important: Hum har jagah direct database query nahi likhenge. Pehle responsibilities samjhenge, phir sahi jagah par code rakhenge.

## Step 3 — Pehla concept: C# class aur object
Database banane se pehle socho ki ek product ke paas kya information hoti hai:
- Product ID
- Product Name
- Price
- Available Stock
C# mein is information ko represent karne ke liye hum Product class bana sakte hain.

<img width="381" height="234" alt="image" src="https://github.com/user-attachments/assets/79beffe4-659f-43eb-995b-5225be6670fc" />

## Step 4 — Class se object kaise banta hai?
Class blueprint hai. Object us blueprint se banaya gaya actual product hai.

<img width="268" height="236" alt="image" src="https://github.com/user-attachments/assets/37e8686e-0b87-4c41-a081-05c27a3d4d55" />

Output:
