# Ashcorp Wishlist API

A multi-store wishlist management and analytics backend developed for Ashcorp's Shopify ecommerce platforms, Ashluxe and Ashluxury.

The application provides a centralised backend service for managing customer wishlists, product collections, wishlist sharing, profile images, and wishlist-related ecommerce activities. It also integrates with Shopify to track orders and customer interactions, providing analytics and reporting through a web-based dashboard.

The service is built with Node.js and Express, uses PostgreSQL for data persistence, and leverages Amazon Web Services (AWS) for application hosting and image storage.

## Key Features

### 1. Wishlist Management
- Create and manage customer wishlists.
- Retrieve wishlist information using customer or wishlist IDs.
- Store customer profile information and profile images.
- Retrieve wishlist collections with pagination.
- Track wishlist activity and customer engagement.

### 2. Collection Management
- Create multiple collections within a customer's wishlist.
- Add and remove products from collections.
- Update collection information.
- Generate unique sharing IDs for collections.
- Support public wishlist sharing.
- Configure collection expiry dates and visibility.
- Associate delivery addresses with collections.

### 3. Product Management
- Add products to wishlist collections.
- Prevent duplicate products within the same collection.
- Update product variants.
- Remove products from collections.
- Store product information, including product IDs, handles, titles, descriptions, prices, images, quantities, and variant IDs.

### 4. Wishlist Image Management
- Accept customer profile image uploads.
- Process and resize uploaded images using Sharp.
- Store images in Amazon S3.
- Retrieve image URLs for frontend consumption.

### 5. Shopify Integration
- Integrate with Shopify Admin GraphQL API.
- Retrieve Shopify order information.
- Associate Shopify orders with wishlist share IDs.
- Process Shopify order creation webhooks.
- Process cart update webhooks.
- Track products purchased or added to carts through shared wishlists.
- Maintain separate Shopify store configurations and access credentials for Ashluxe and Ashluxury.

### 6. Wishlist Analytics
- Track wishlist creation and usage.
- Monitor the number of customers using the wishlist feature.
- Track total wishlist product additions.
- Monitor returning wishlist users.
- Track products added to carts from wishlists.
- Track products purchased or gifted through wishlists.
- Identify the most wishlisted products.
- Calculate wishlist adoption, engagement, cart conversion, and purchase conversion rates.


## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime |
| Express.js | REST API framework |
| PostgreSQL | Relational database |
| AWS EC2 | Application hosting |
| Amazon S3 | Profile image storage |
| AWS SDK for JavaScript | AWS service integration |
| Shopify Admin GraphQL API | Shopify order retrieval |
| Shopify Webhooks | Ecommerce event processing |
| Sharp | Image processing and resizing |
| Multer | File upload handling |
| PM2 | Node.js process management |
| EJS | Dashboard template rendering |
| CORS | Cross-origin request handling |

## Architecture

The application operates as a central backend service connecting Shopify storefronts, the wishlist database, AWS storage, and the analytics dashboard.

```text
                  SHOPIFY STOREFRONTS
                   /              \
                Ashluxe          Ashluxury
                   \              /
                    \            /
                 WISHLIST REST API
                    Node.js
                   Express.js
                       |
          +------------+------------+
          |            |            |
      PostgreSQL    Amazon S3    Shopify API
          |            |            |
      Wishlist       Profile      Orders and
      Collections    Images       Webhooks
      Products
      Analytics
          |
     Analytics Dashboard
          |
       EJS Views
```

## API Endpoints

The following are the principal endpoints implemented in the application. The Ashluxury routes use the `/ashluxury` namespace for their corresponding wishlist operations.

### Wishlist Operations

| Method | Endpoint | Description |
|---|---|---|
| POST | `/wishlist/:wishlistId` | Retrieve wishlist and collections with pagination |
| POST | `/wishlist/:wishlistId/collection` | Create a collection |
| POST | `/wishlist/:wishlistId/upload` | Upload wishlist profile image |

### Collection Operations

| Method | Endpoint | Description |
|---|---|---|
| GET | `/collection/:collectionId` | Retrieve collection by ID |
| POST | `/share/:shareId` | Retrieve a publicly shared collection |
| POST | `/collection/:collectionId/product` | Add product to collection |
| PUT | `/collection/:collectionId/product/:productId/variant` | Update product variant |
| DELETE | `/collection/:collectionId/product/:productId` | Remove product from collection |
| PUT | `/collection/:collectionId` | Update collection details and delivery address |

### Shopify Webhooks

| Method | Endpoint | Description |
|---|---|---|
| POST | `/shopify_order_create` | Process Shopify order creation |
| POST | `/shopify_cart_update` | Track wishlist products added to cart |
| POST | `/shopify_order_create_ashluxury` | Process Ashluxury order creation |
| POST | `/shopify_cart_update_ashluxury` | Track Ashluxury wishlist cart activity |

### Dashboard and Reporting

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Ashluxe analytics dashboard |
| GET | `/ashluxury` | Ashluxury analytics dashboard |
| GET | `/shopify_orders` | Retrieve Shopify order information |

## Database Structure

The application uses PostgreSQL to manage wishlist records, collections, products, customer information, and analytics.

Principal database entities include:

- `wishlist` – Customer wishlist profiles.
- `collectionitem` – Wishlist collections.
- `collectionitem_product` – Products associated with collections.
- `collectionitem_deliveryaddress` – Collection delivery addresses.
- `wishlist_analytics` – Customer wishlist activity.
- `wishlist_orders` – Shopify orders associated with shared wishlists.
- `collectionitem_product_gifted` – Gifted product activity.
- `collectionitem_product_carted` – Carted product activity.
- `processed_webhooks` – Processed Shopify webhook records.

Ashluxury has corresponding store-specific tables using the `ashluxury_` prefix.

## Installation and Setup

### Requirements

- Node.js
- npm
- PostgreSQL database
- AWS account with appropriate S3 permissions
- Shopify Admin API credentials for the connected stores

### Clone the Repository

```bash
git clone https://github.com/Ashcorp-it/Ash-Pwt.git
cd Ash-Pwt
```

### Install Dependencies

```bash
npm install
```

### Environment Configuration

Create a `.env` file in the project root and configure the required environment variables.

```env
PORT=5000

DB_HOST=
DB_USER=
DB_PASS=
DB_NAME=
DB_PORT=

BUCKET_NAME=
BUCKET_REGION=
```

The application also requires Shopify store URLs and Admin API access tokens, which are retrieved through its secrets configuration module.

AWS credentials should be configured through an appropriate AWS credential provider, preferably an EC2 IAM role with the necessary S3 permissions.

**Security:** Never commit `.env` files, Shopify access tokens, database credentials, or AWS secrets to the repository.

### Start the Application

```bash
npm start
```

The application initialises its configuration through the bootstrap module and starts the Express server on the configured port.

## AWS Deployment

The application is hosted on an AWS EC2 instance.

Its infrastructure includes:

- **Amazon EC2:** Hosts and runs the Node.js backend.
- **Amazon S3:** Stores customer wishlist profile images.
- **PostgreSQL:** Stores wishlist, collection, product, order, and analytics records.
- **PM2:** Manages the Node.js application process.

### PM2 Process Management

Start the application:

```bash
pm2 start server.js --name wishlist
```

Save the process configuration:

```bash
pm2 save
```

Check application status:

```bash
pm2 status
```

View application logs:

```bash
pm2 logs wishlist
```

Restart the application:

```bash
pm2 restart wishlist
```

## Supported Stores

The backend currently supports two Shopify ecommerce storefronts:

**Ashluxe**
- Customer wishlist management.
- Product collections and sharing.
- Shopify order and cart activity tracking.
- Wishlist analytics and reporting.

**Ashluxury**
- Independent wishlist data management.
- Product collections and sharing.
- Shopify order and cart activity tracking.
- Separate analytics and reporting.

Both storefronts are served through the same backend application while maintaining separate store-specific database records and Shopify credentials.

## Repository

GitHub: https://github.com/Ashcorp-it/Ash-Pwt

## Maintenance and Development

The application is designed to support ongoing development, maintenance, and integration with Shopify storefronts.

Future enhancements can include expanded analytics, additional ecommerce integrations, improved webhook processing, and further dashboard capabilities.

---

**Developed and maintained by Ashcorp IT.**