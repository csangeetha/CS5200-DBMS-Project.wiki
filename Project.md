# **Online Food Ordering**

## Problem Statement: 

A customer can login to the app through login credentials. Once logged in, a list of hotels/restaurants nearby will be displayed. The customer can select a hotel/restaurant based on his/her choice. After selecting the hotel/restaurant of their choice, a list of food menus will be displayed. A customer can browse through the menu and add food items to the cart which they want to order and can place an order. A customer can also cancel their order if they wish to. Apart from ordering food customer can give feedback about a restaurant, rate and review the service and food as well as upload pictures of restaurant and food. A customer can also add restaurant and food as favourites. A restaurant owner can create, manage the restaurant, food menu, add, modify food pricing and respond to feedback and reviews provided by the customer. Chef of the restaurant can upload food recipes, update order status, respond to feedback and reviews provided by the customer and also change food recipes if required.

## Description:

**Interaction between user and domain:**

We will be developing an online food ordering application which includes the features mentioned in the problem statement. There will be 3 main human users: customer, restaurant owner and chef. There will be 4 major domains: food menu, restaurant, food recipes and ratings and review.

A customer can login using credentials. He/she can browse through the list of restaurants and select the one that they like. Once inside the restaurant page, they can browse through the food menu and select the food of their choice. Once all the selected food items are in the cart they can place an order. Apart from ordering food the customer can provide feedback, rate and review the restaurant, food and service. They can also upload pictures of the restaurant and ordered food. Customers can also customize their orders which will be specially handled by the chef.

A restaurant owner can create/manage a restaurant, food menu, create/manage the food pricing, provide additional promotional offers and discounts, can also respond or comment on customers’ reviews and feedback. The owner can also modify the food menu based on customer feedback. 

Chef manages food preparation, manages order status, uploads food recipes, modify food recipe based on customers’ feedback and reviews. A chef can also respond or comment on customers’ reviews and feedback. Restaurant owner along with chef can discuss and modify food menu based on customer reviews and feedback. They can also modify food pricing and offer discounts based on customer ratings. 

Interaction between domains has been vaguely shown in the description. It has been illustrated in the Class diagram in detail.

**Interaction between the users:** 

1.	Customer – Chef  

    * 	A customer can ask for a customized order and the chef will manage the order.

    * 	A customer can give feedbacks and the chef will respond to the customer.

2.	Customer – Restaurant Owner

    * 	A restaurant owner creates promotion code for the customer.

    * 	A customer can review and rate a restaurant, the owner responds to queries and reviews.

3.	Chef - Restaurant Owner

    * 	Chef and restaurant owner interact regarding food menu and its pricing.

    * 	Chef and restaurant give feedbacks to each other.


## API and its usage:

We are using Zomato API taken from the programmable web. The link to the API is https://developers.zomato.com/api. The documentation can be found here - https://developers.zomato.com/documentation. The API returns data in JSON and XML format. We are using the JSON format to render the data we query. Also, we are going to extract and display the restaurants, their reviews and ratings, associated photos and daily menu in our project. We are also going to use their search based on cities, location and cuisine to shorten the list for a Customer based on his/her filters. 
