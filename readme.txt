------------------------------------------------------------------------------------------------------
//first bugged code
<!DOCTYPE html>
<html>
<head>
<style>
.pricing {
width: 300px;
margin: auto;
background-color: #fff;
box-shdow: 0 0 10px #ccc;
padding: 10px;
text-align: left;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
}
</style>
</head>
<body>

<div class="pricing">
<h2 class="title">Basic Plan<h2>
<p class="price">$9.99 /month</p>

<ul class="features">
<li>1 GB Storage</li>
<li>Basic Support</li>
<li>All Core Features</li>
</ul>

<button class="btn">Start Trial</button>
</div>

</body>
</html>




--------------------------------------------------------------------------------------------------------------
//debugged code 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
.pricing {
width: 300px;
max-width: 90%;
margin: auto;
background-color: #fff;
box-shadow: 0 0 10px #ccc;
padding: 20px;
text-align: left;
border-radius: 8px;
}

.title {
font-size: 22px;
font-weight: bold;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
cursor: pointer;
}

/* Responsive design */
@media (max-width: 480px) {
.pricing {
width: 95%;
padding: 15px;
}
.title {
font-size: 20px;
}
.price {
font-size: 16px;
}
}

body {
font-family: Arial, sans-serif;
margin: 0;
padding: 20px;
background-color: #f5f5f5;
}
</style>
</head>
<body>

<div class="pricing">
<h2 class="title">Basic Plan</h2>
<p class="price">$9.99 /month</p>

<ul class="features">
<li>1 GB Storage</li>
<li>Basic Support</li>
<li>All Core Features</li>
</ul>

<button class="btn">Start Trial</button>
</div>

</body>
</html>




-----------------------------------------------------------------------------------------------------------
//prompt used 
I have a 3-card product gallery built with HTML/CSS/JS. Each card has a title, price, and image. 

I want you to refactor it into a **reusable JavaScript component** called Card(title, price, image) so that I can easily generate any number of product cards by passing different data. 
The component should: 
- Generate the HTML for the card
- Include hover effects and fade-in animation
- Work with the existing CSS
- Be easy to call multiple times for different products

Provide the updated JS code and an example of how to render 3 different cards using this component.


-----------------------------------------------------------------------------------------------------------
//last code
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<style>
.product-card {
width: 300px;
max-width: 90%;
margin: 20px auto;
background-color: #fff;
box-shadow: 0 4px 8px rgba(0,0,0,0.1);
padding: 20px;
text-align: left;
border-radius: 12px;
transition: all 0.3s ease;
opacity: 0;
transform: translateY(20px);
animation: fadeInUp 0.6s ease forwards;
}

.product-card:hover {
transform: translateY(-5px);
box-shadow: 0 8px 25px rgba(0,0,0,0.15);
}

@keyframes fadeInUp {
to {
opacity: 1;
transform: translateY(0);
}
}

.product-image {
width: 100%;
height: 200px;
object-fit: cover;
border-radius: 8px;
margin-bottom: 15px;
}

.title {
font-size: 22px;
font-weight: bold;
margin-bottom: 10px;
color: #333;
}

.price {
font-size: 18px;
color: green;
}

.features {
list-style: none;
padding-left: 0;
}

.features li {
padding: 4px;
border-bottom: 1px solid #eee;
}

.btn {
background: blue;
color: white;
padding: 10px 20px;
border: none;
margin-top: 10px;
}

.btn:hover {
background: darkblue;
cursor: pointer;
}

/* Responsive design */
@media (max-width: 480px) {
.pricing {
width: 95%;
padding: 15px;
}
.title {
font-size: 20px;
}
.price {
font-size: 16px;
}
}

body {
font-family: Arial, sans-serif;
margin: 0;
padding: 20px;
background-color: #f5f5f5;
}

.product-gallery {
display: flex;
flex-wrap: wrap;
justify-content: center;
gap: 20px;
max-width: 1200px;
margin: 0 auto;
}

@media (max-width: 768px) {
.product-gallery {
flex-direction: column;
align-items: center;
}
}
</style>
</head>
<body>

<div class="product-gallery" id="productGallery">
<!-- Cards will be generated here by JavaScript -->
</div>

<script>
// Reusable Card Component
class Card {
constructor(title, price, image, features = [], buttonText = "Buy Now") {
this.title = title;
this.price = price;
this.image = image;
this.features = features;
this.buttonText = buttonText;
}

// Generate HTML for the card
generateHTML() {
const featuresHTML = this.features.length > 0 
? `<ul class="features">${this.features.map(feature => `<li>${feature}</li>`).join('')}</ul>`
: '';

return `
<div class="product-card">
<img src="${this.image}" alt="${this.title}" class="product-image" onerror="this.src='https://via.placeholder.com/300x200?text=No+Image'">
<h2 class="title">${this.title}</h2>
<p class="price">${this.price}</p>
${featuresHTML}
<button class="btn">${this.buttonText}</button>
</div>
`;
}

// Render the card to a container
render(container) {
if (typeof container === 'string') {
container = document.getElementById(container);
}
if (container) {
container.insertAdjacentHTML('beforeend', this.generateHTML());
}
}
}

// Example usage: Create and render 3 different product cards
document.addEventListener('DOMContentLoaded', function() {
const gallery = document.getElementById('productGallery');

// Card 1: Laptop
const laptopCard = new Card(
"Gaming Laptop Pro",
"$1,299.99",
"https://images.unsplash.com/photo-1496181133206-80ce9b88a853?w=300&h=200&fit=crop",
["16GB RAM", "RTX 4070", "1TB SSD", "144Hz Display"],
"Add to Cart"
);

// Card 2: Smartphone
const phoneCard = new Card(
"SmartPhone X",
"$899.99",
"https://images.unsplash.com/photo-1511707171634-5f897ff02aa9?w=300&h=200&fit=crop",
["128GB Storage", "Triple Camera", "5G Ready", "All-Day Battery"],
"Order Now"
);

// Card 3: Headphones
const headphoneCard = new Card(
"Wireless Headphones",
"$199.99",
"https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=300&h=200&fit=crop",
["Noise Cancelling", "30hr Battery", "Premium Sound", "Comfortable Fit"],
"Buy Now"
);

// Render all cards
laptopCard.render(gallery);
phoneCard.render(gallery);
headphoneCard.render(gallery);
});
</script>

</body>
</html>