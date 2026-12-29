# StyleX

A mobile fashion store built with **React Native and Expo**, backed by **Node.js, Express and MySQL**.

Shoppers can search by product, save favourites, manage delivery addresses and review past orders. Administrators can create, edit and remove catalogue items through the API.

## The last item

<img src="./checkout.svg" width="100%" alt="Two shoppers request the last unit. A stock check allows one order and leaves the other cart intact.">

A cart is a shopping list, not a reservation. Two shoppers can have the same last item in their carts. I made checkout the point where the server decides whether an order can go through.

1. **Read the cart.** The API locks the relevant cart and product rows and combines quantities for the same product.
2. **Check stock.** The database reduces stock only if enough units remain. If a product has sold out, the transaction rolls back.
3. **Save the order.** The API stores the delivery address, product names, selected options and prices before clearing the cart. A later catalogue change won’t rewrite the receipt.

## API test scenarios

| Scenario | Expected result |
| --- | --- |
| Two shoppers order the last unit concurrently | One order is created (201). The other request returns a conflict (409). |
| One shopper taps checkout twice | Only one request creates an order. |
| A shopper selects a new default address | Exactly one address remains the default. |
| A customer tries to edit a product | The API rejects the change. |

The source code is private. This case study documents the design and the expected behaviour covered by the API tests.

[More work by Dileni](https://github.com/DileniUDW) · [Explore SkillHub](https://github.com/DileniUDW/SkillHub-Project)

