# 📱 BankAccount SMS Notification System using Twilio

## 📝 Description

This Python script implements a simple `BankAccount` class that supports **deposit** and **withdrawal** operations and sends **SMS notifications** to the user using the **Twilio API**. It also includes **custom exception handling** for invalid transactions such as overdrawing or attempting to deposit a non-positive amount.

---

## 💼 Features

- **BankAccount Class**
  - Stores `account_number`, `balance`, and `phone_number`.
  - Integrates with Twilio API to send SMS notifications on transactions.

- **Custom Exception**
  - `InvalidAccountError` is raised for:
    - Withdrawals exceeding the current balance.
    - Deposits with non-positive amounts.

- **Twilio Integration**
  - Sends real-time SMS messages on:
    - Successful withdrawals or deposits.
    - Errors like insufficient funds or invalid deposit amounts.

- **User Interaction**
  - Prompts the user to enter withdrawal and deposit amounts.
  - Handles exceptions gracefully and provides user feedback.

---

