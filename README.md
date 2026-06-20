# Centralized Inventory Dashboard

This project provides a robust, SQL-driven solution for e-commerce businesses managing inventory across **Shopee, Lazada, TikTok Shop, Amazon, Noon, and Shopify.** By consolidating multi-channel data into a single source of truth, this system eliminates inventory fragmentation and prevents costly stock-outs.

### 🎯 The Problem
Multi-channel selling often leads to operational silos. Sellers struggle to maintain stock accuracy across different platforms, leading to overselling, customer dissatisfaction, and lost revenue. Managing these platforms manually is inefficient and prone to human error.

### 🚀 The Solution
As an E-commerce Operations Specialist, I designed this dashboard to automate inventory monitoring:
*   **Centralized Tracking:** Unified inventory data for all your storefronts.
*   **Proactive Alerts:** Automated identification of low-stock items based on defined `reorder_levels`.
*   **Operational Scalability:** Enables store managers to pivot from reactive stock-checking to data-driven replenishment strategies.

---

### 🛠 My Service Offerings
I help businesses scale by providing end-to-end operational support:
1.  **Automation of Inventory Reports:** Developing dashboards that monitor stock levels and flag reorder needs.
2.  **Listing Compliance & Optimization:** Ensuring your product listings follow marketplace algorithms for maximum visibility.
3.  **Data-Driven Sales Strategy:** Analyzing profit margins and return rates to optimize your product catalog.
4.  **Supply Chain Streamlining:** Managing backend systems to ensure smooth fulfillment.
5.  **Multichannel Presence Management:** Serving as your Operations Lead to synchronize activities across all your storefronts.

---

### 📊 Data Documentation: `inventory_data.csv`
This file serves as the centralized database for the Inventory Dashboard, acting as the "Source of Truth" for stock levels.

**Column Definitions:**
*   **`product_id`**: Unique alphanumeric identifier for accurate tracking.
*   **`product_name`**: Specific description of the item.
*   **`platform`**: The marketplace (Shopee, Lazada, TikTok, Amazon, Noon, Shopify).
*   **`current_stock`**: Real-time quantity available.
*   **`reorder_level`**: Threshold value to trigger restocking alerts.

### 📌 How to Use
1. Export your inventory data from your marketplaces.
2. Load the data into the system.
3. Run the analysis to generate your "Urgent Restock" report.
4. Check the `inventory_data.csv` file in this repository to see the system in action.
