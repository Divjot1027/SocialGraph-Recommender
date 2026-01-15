# SocialGraph-Recommender

A Python-based social media analysis engine that simulates backend recommendation algorithms. This project processes raw user data to suggest connections ("People You May Know") and content ("Pages You May Like") using graph-based logic and collaborative filtering.

## 📂 Project Structure

* **`DataCleansing.ipynb`**: Preprocessing pipeline to handle missing values, remove duplicates, and filter inactive users from raw JSON data.
* **`PeopleYouMayKnow.ipynb`**: Implements a **Mutual Friends** algorithm to recommend new connections based on second-degree relationships.
* **`PagesYouMayLike.ipynb`**: Implements two recommendation strategies:
    1.  **Friend-Based:** Suggests pages popular among a user's direct circle.
    2.  **Taste-Based:** Uses collaborative filtering to find users with similar interests and recommends their liked pages.
* **`data_massive.json`**: The primary dataset containing a complex network of 30 users and 27 pages.

## 🚀 Getting Started

### Prerequisites
* Python 3.x
* Jupyter Notebook

### Usage
1.  Clone the repo:
    ```bash
    git clone [https://github.com/yourusername/SocialGraph-Recommender.git](https://github.com/yourusername/SocialGraph-Recommender.git)
    ```
2.  Open `DataCleansing.ipynb` to see how the raw data (`data.json`) is sanitized.
3.  Run `PeopleYouMayKnow.ipynb` to generate friend suggestions for specific users.
4.  Run `PagesYouMayLike.ipynb` to compare friend-based vs. taste-based content recommendations.

## 💡 Algorithms Used
* **Link Prediction:** Ranks potential friends by the count of mutual connections.
* **Collaborative Filtering:** Identifies users with intersecting `liked_pages` to predict future interests.
