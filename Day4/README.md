Sweet Crumbs Home Bakery Chatbot 🍰

A simple AI-powered chatbot built using Python that helps customers check bakery prices, opening hours and place cake orders through conversation.

 Technologies Used
- Python & Google Colab
- Groq API (Llama 3.3 70B)
- LangChain & LangGraph
- Pydantic
- gspread & Google Sheets
Features
- Checks cake prices and calculates totals.
- Provides bakery opening hours.
- Collects customer details for orders.
- Supports eggless cake requests.
- Validates order details using Pydantic.
- Automatically saves orders to Google Sheets.
- Maintains conversation history during the session.
Menu
| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |
Working
1. The customer sends a message to the chatbot.
2. The AI agent understands the request and selects the appropriate tool.
3. `get_price` calculates prices and `is_open` checks bakery timings.
4. For orders, the chatbot collects the required details.
5. Pydantic validates the order information.
6. `log_order` saves the order and total price in Google Sheets.
7. The chatbot responds to the customer.
Order Details Stored
Name, item, quantity, pickup date, eggless preference and total price.
Conclusion
This project demonstrates how an AI agent can use tools, validate data and integrate with Google Sheets to automate a simple bakery ordering process.

