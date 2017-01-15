Code review feedback

1. Unique product names and category names
2. min validator for prices and quantities
3. photo: isUrl validator
4. product has array of strings for category
5. do prices in cents to avoid float issues
6. move associations to models index
7. router param might be useful to capture findById in one place
8. idAsNumber might not be necessary
9. handle if product or order is null send 404 (with router params)
10. Keep commenting
11. consider auth for reviews routes (mustBeLoggedIn middleware, ex. in users)
12. Eliot going to pair with Sean on order routes for total
13. Nested .then on add single item to an order route
14. have route above take an optional quantity and eliminate quantity route
15. adding several items to order has nested .then as does delete on orders
16. don’t have route tests
17. make categories array on products to handle products/category relations