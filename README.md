# Abhi-book-store
A simple bookstore webpage built using HTML. It displays book cards, descriptions, and action buttons like Buy Now, View Cart, and Checkout.
<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8">
  <title>XYZ Bookstore Page</title>
</head>

<body>

  <h1>Abhi Bookstore</h1>

  <p>Browse our collection of amazing books!</p>

  <div class="card-container">

    <div class="card" id="sally-adventure-book">
      <h2>Abhi's SciFi Adventure</h2>

      <p>
        This is an epic story of Abhi and her dog shan
        as they navigate through other worlds.
      </p>

      <button class="btn">Buy Now</button>
    </div>

    <div class="card" id="rahul-cooking-book">
      <h2>Rahul's Cooking Adventure</h2>

      <p>
        This is the story of Rahul as he learns to cook
        everything from pizza to pasta, one recipe at a time.
      </p>

      <button class="btn">Buy Now</button>
    </div>

  </div>

  <p>Review your selections and continue to checkout.</p>

  <div class="btn-container">
    <button id="view-cart-btn" class="btn">View Cart</button>

    <button id="checkout-btn" class="btn">Checkout</button>
  </div>

</body>

</html>
