# PCGenius – Requirements Document

## 1. Problem Statement

Computer retailers lose approximately 40% of walk-in customers due to "showrooming", where customers visit the store, explore products, but later purchase online from platforms like Amazon or Flipkart for lower prices.

This happens because:

- Salespeople cannot fully understand customer needs
- Customers are confused by technical specifications
- Lack of real-time comparison with online prices
- No intelligent recommendation system

PCGenius solves this by providing an AI-powered assistant for salespeople.

---

## 2. Solution Overview

PCGenius is an AI-powered tablet application that acts as a real-time co-pilot for showroom salespeople. It listens to customer requirements, generates a customer profile, and recommends the best laptop from the store inventory.

It also provides price comparison, EMI options, and accessory recommendations to increase in-store conversions.

---

## 3. Functional Requirements

### 3.1 Customer Profiling

The system should:

- Ask behavioral questions (example: number of browser tabs, usage type)
- Identify customer category (Student, Gamer, Office User, Video Editor)
- Generate an AI-based customer profile

---

### 3.2 Inventory Matching

The system should:

- Fetch available laptops from inventory
- Match laptops with customer profile
- Recommend top 3 suitable laptops

---

### 3.3 Price Comparison

The system should:

- Fetch online prices from Amazon and Flipkart APIs
- Compare online vs store price
- Show value benefits of store purchase

---

### 3.4 EMI and Offer Calculation

The system should:

- Calculate EMI based on bank offers
- Display monthly payment options
- Show financing options

---

### 3.5 Accessory Recommendation

The system should:

- Suggest accessories such as mouse, bags, keyboards
- Recommend based on selected laptop model

---

### 3.6 Visual Comparison

The system should:

- Display performance comparison charts
- Help customers understand performance visually

---

## 4. Non-Functional Requirements

Performance:
- Response time less than 2 seconds

Scalability:
- Support multiple showroom users

Reliability:
- High availability cloud infrastructure

Security:
- Secure data storage

Usability:
- Simple UI for salespeople

---

## 5. Business Requirements

Store owners should be able to:

- Increase conversion rate
- Reduce customer loss to online platforms
- Increase accessory sales
