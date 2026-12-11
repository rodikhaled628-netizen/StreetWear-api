# StreetWear E-Commerce API

A RESTful Back-End API built with **PHP & Laravel** to power the product catalog and inventory operations for a streetwear e-commerce storefront (**99 NINETY NINE**).

---

## 🚀 API Endpoints (`/api`)

| Method | Endpoint | Action | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/products` | `index` | Retrieve a list of all streetwear products |
| `POST` | `/api/products` | `store` | Create and store a new product |
| `GET` | `/api/products/{id}` | `show` | Retrieve details of a specific product |
| `PUT/PATCH` | `/api/products/{id}` | `update` | Update an existing product's details |
| `DELETE` | `/api/products/{id}` | `destroy` | Remove a product from the catalog |
| `GET` | `/api/user` | `auth` | Get authenticated user details (Laravel Sanctum) |

---

## 🛠️ Tech Stack
- **Framework:** Laravel (PHP)
- **Database:** MySQL / SQLite (Eloquent ORM & Migrations)
- **Authentication:** Laravel Sanctum
- **API Testing:** Postman

---

## ⚙️ Local Setup
1. Clone the repository: `git clone https://github.com/rodikhaled628-netizen/StreetWear-api.git`
2. Install dependencies: `composer install`
3. Copy `.env.example` to `.env` and configure database credentials
4. Generate app key: `php artisan key:generate`
5. Run migrations: `php artisan migrate`
6. Start local server: `php artisan serve`

---

## 👩‍💻 Author
**Roudaina Khaled** — Back-End Web Developer (PHP & Laravel) | MIS Graduate
