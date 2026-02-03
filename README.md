# Luxury Fashion - E-Commerce Platform

A modern Arabic e-commerce platform for luxury fashion and beauty products, built with React and Firebase.

---

## 🌐 Public Pages (Customer-Facing)

### 🏠 Home Page

- **Hero Slider**: Dynamic carousel showcasing featured products and promotions
- **Promotional Banner**: Customizable promotional section with countdown timers
- **Most Ordered Products**: Displays best-selling products based on order data
- **Featured Products**: Curated selection of highlighted products
- **Brand Showcase**: Scrolling marquee of all available brands
- **Category Navigation**: Quick access to product categories

### 🛍️ Products Page

- **Advanced Filtering**:
  - Filter by category and subcategory
  - Filter by brand
  - Price range slider
  - Sale items filter
- **Search Functionality**: Real-time product search by name
- **Sorting Options**: Sort by price (high/low), name, or newest
- **Pagination**: 8 products per page for optimal performance
- **Responsive Sidebar**: Collapsible filter panel for mobile devices

### 📦 Product Detail Page

- **Image Gallery**: Multiple product images with zoom capability
- **Product Variants**: Support for different sizes, colors, and variants
- **Stock Information**: Real-time stock availability display
- **Product Feedback**: Customer reviews and ratings display
- **Add to Cart**: Variant selection and quantity control
- **Related Products**: Suggestions based on category/brand

### 🛒 Cart & Checkout

- **Shopping Cart**: Add, remove, and update product quantities
- **Coupon System**: Apply discount codes at checkout
- **Shipping Selection**: Choose from available delivery areas
- **Invoice Preview**: Review order before submission
- **Customer Information**: Collect name, phone, address, and email
- **Stock Validation**: Automatic verification of product availability
- **Order Confirmation**: Success modal with order ID

### ℹ️ About Page

- Company information and story
- Brand mission and values

### 📞 Contact Page

- Contact form for customer inquiries
- Business information display

---

## 🔐 User Roles

### 👤 Customer (Public User)

- Browse products and categories
- View product details and reviews
- Add products to cart
- Place orders
- Apply coupon codes
- Submit product feedback after purchase

### 👨‍💼 Administrator

- Full access to admin dashboard
- Manage all aspects of the store
- View statistics and analytics
- Process and update orders
- Protected by Firebase Authentication

---

## 🎛️ Admin Dashboard

### 📊 Dashboard Overview

The main admin dashboard provides:

- **Quick Statistics**: Total orders, products, brands, and categories count
- **Order Status Summary**: Orders organized by status (Pending, Processing, Delivering, Completed, Rejected)
- **Quick Navigation**: Direct links to all management sections
- **Notification Settings**: Enable/disable push notifications for new orders
- **Data Refresh**: Manual refresh button for real-time updates
- **Last Update Timestamp**: Shows when data was last refreshed

---

## 🛠️ Admin Management Pages

### 📦 Order Management

- **Order List**: View all orders with customer details
- **Status Management**: Update order status through workflow:
  - `قيد الانتظار` (Pending)
  - `قيد التنفيذ` (Processing)
  - `قيد التوصيل` (Delivering)
  - `منجز` (Completed)
  - `مرفوض` (Rejected)
- **Order Filtering**: Filter by status, search by customer name/phone
- **Date Range Filter**: Filter orders by date range
- **Order Details**: Expandable view with full order information
- **Statistics Panel**: Revenue and order count summaries
- **Pagination**: 5 orders per page
- **Auto-Refresh**: Automatic data refresh every 2 minutes

### 🛍️ Product Management

- **Product CRUD**: Create, read, update, and delete products
- **Image Management**:
  - Upload multiple product images
  - Automatic WebP conversion for optimization
  - Drag-and-drop reordering
- **Variant Support**: Create products with multiple sizes/colors
- **Stock Management**: Track inventory levels
- **Product Badges**:
  - New product badge
  - On-demand (ع الطلب) badge
  - Featured product marking
- **Advanced Filtering**:
  - By category and brand
  - By stock status (in stock, low stock, out of stock)
  - By badges
  - Price range filter
- **Bulk Actions**: Quick stock updates
- **Search & Pagination**: 10 products per page

### 📁 Category Management

- **Category CRUD**: Full management of product categories
- **Subcategories**: Create nested category structure
- **Category Images**: Upload and manage category images
- **Search & Pagination**: 8 categories per page

### 🏷️ Brand Management

- **Brand CRUD**: Full management of brands
- **Brand Details**:
  - Brand name and description
  - Logo upload
  - Country of origin
  - Website URL
- **Search & Pagination**: 6 brands per page

### 🎠 Hero Slides Management

- **Slide CRUD**: Manage homepage carousel slides
- **Drag & Drop Reordering**: Change slide order easily
- **Slide Content**:
  - Title and subtitle
  - Background image
  - Call-to-action button
  - Active/inactive toggle
- **Image Optimization**: Automatic WebP conversion

### 📢 Promotional Banner

- **Banner Configuration**:
  - Enable/disable banner
  - Banner title and description
  - Background image or color
  - Countdown timer for promotions
- **Link Settings**: Configure CTA button destination

### 🚚 Shipping Management

- **Delivery Areas**: Add and manage shipping zones
- **Pricing**: Set delivery prices per area
- **Active/Inactive**: Toggle areas availability
- **Sorting**: Alphabetical organization

### 💰 Discount Management

- **Discount Types**:
  - By specific products
  - By category (all products in category)
  - By brand (all products of brand)
- **Discount Methods**:
  - Percentage discount
  - Fixed amount discount
- **Expiration Dates**: Set discount validity periods
- **Discount Names**: Custom names for identification
- **Active Discounts View**: See all currently applied discounts
- **Edit/Remove**: Modify or remove existing discounts
- **Automatic Expiration**: System removes expired discounts

### 🎟️ Coupon Management

- **Coupon CRUD**: Create and manage discount codes
- **Coupon Settings**:
  - Discount type (percentage or fixed)
  - Minimum purchase requirement
  - Maximum discount cap (for percentage)
  - Usage limit tracking
  - Expiration date
- **Stackability Option**: Allow/disallow use with discounted items
- **Active/Inactive Toggle**: Enable or disable coupons
- **Usage Statistics**: Track coupon usage count

### ⭐ Feedback Management

- **Review Moderation**: Approve or reject customer reviews
- **Filter Options**:
  - Pending reviews
  - Approved reviews
  - Rejected reviews
  - All reviews
- **Statistics**: Count of pending, approved, and rejected feedback
- **Product Association**: View which product each review belongs to
- **Delete Option**: Remove inappropriate reviews

### 📈 Statistics Page

- **Overview Metrics**:
  - Total orders and revenue
  - Total products and customers
  - Total feedbacks, categories, and brands
- **Order Analytics**:
  - Orders by status breakdown
  - Monthly order trends
  - Revenue calculations (with/without delivery fees)
- **Product Performance**:
  - Most ordered products
  - Top-selling items
  - Out of stock products count
- **Activity Log**: Recent system activities
- **Date Filtering**: Filter statistics by time periods
- **Custom Date Range**: Select specific date ranges

### 👥 Visitor Statistics

- **Real-Time Tracking**:
  - Total visitors count
  - Currently online visitors
  - Peak visitors today
- **Date Range Analysis**:
  - Today's visitors
  - Weekly visitors
  - Monthly visitors
  - Custom date range
- **Order Correlation**: Compare visitors to orders ratio

---

## 🔔 Notification System

- **Push Notifications**: Real-time alerts for new orders
- **iOS PWA Support**: Progressive Web App notifications
- **Test Notifications**: Send test notifications to verify setup
- **Enable/Disable**: Toggle notifications from dashboard

---

## 🛡️ Security Features

- **Protected Routes**: All admin pages require authentication
- **Firebase Authentication**: Secure admin login
- **Session Management**: Automatic session handling
- **Role-Based Access**: Only authenticated admins can access management pages

---

## 🌍 Localization

- **Arabic Language**: Full RTL (Right-to-Left) support
- **Palestinian Timezone**: Date/time displayed in local timezone
- **Arabic Currency**: Prices displayed in local format

---

## ⚡ Performance Features

- **Data Caching**: Smart caching for faster load times
- **Image Optimization**: Automatic WebP conversion
- **Lazy Loading**: Images load on demand
- **Pagination**: All lists are paginated for performance
- **Auto-Cleanup**: Automatic cleanup of inactive visitor sessions

---

## 📱 Responsive Design

- Fully responsive layout for all screen sizes
- Mobile-optimized admin dashboard
- Touch-friendly interfaces
- Collapsible sidebars and menus
