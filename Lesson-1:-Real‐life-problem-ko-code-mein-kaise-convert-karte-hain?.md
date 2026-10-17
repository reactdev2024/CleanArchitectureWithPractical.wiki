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
Step 2 — Application ke parts samjho

<img width="766" height="396" alt="image" src="https://github.com/user-attachments/assets/d0af2eaf-cc2e-4ac4-9e0e-6a75a7b25f49" />

Ye hamare application ka initial flow hai.
- MVC: Jab server browser ke liye HTML page generate karta hai.
- Web API: Jab server JSON data return karta hai, jise frontend ya doosri applications use kar sakti hain.
- Entity Framework Core (EF Core): C# objects ko database ke saath map karne aur data access karne mein help karta hai.
- Service layer: Business rules rakhti hai, jaise order ka total calculate karna.
- SQL Server: Products aur orders ko persist karta hai.
Important: Hum har jagah direct database query nahi likhenge. Pehle responsibilities samjhenge, phir sahi jagah par code rakhenge.
Step 3 — Pehla concept: C# class aur object
Database banane se pehle socho ki ek product ke paas kya information hoti hai:
- Product ID
- Product Name
- Price
- Available Stock
C# mein is information ko represent karne ke liye hum Product class bana sakte hain.

`public class Product`
`{`
    `public int Id { get; set; }`

    `public string Name { get; set; } = string.Empty;`

    `public decimal Price { get; set; }`

    `public int Stock { get; set; }`
`}`

<html>
<body>
<!--StartFragment--><p>Ab samjho ki humne kya kiya.</p><div>
Code | Real-life meaning
-- | --
class Product | Product ka blueprint
int Id | Product ki unique pehchan
string Name | Product ka naam
decimal Price | Product ki price
int Stock | Available quantity
{ get; set; } | Property ki value read/update karne ke liye

</div><p>Price ke liye <code>decimal</code> use kiya hai, kyunki money calculations mein binary floating-point types, jaise <code>float</code> aur <code>double</code>, se bachna generally better hota hai.</p><!--EndFragment-->
</body>
</html>