# Apple Watch Landing Page

A polished, interactive Apple Watch product landing page created as a college project by Mehak Sharma, CEC CGC Landran.

The page is built with Tailwind CSS and vanilla JavaScript. It includes a product showcase, animated feature cards, model and band selection, a demo checkout flow, payment options, form validation, coupon support, and an order confirmation screen.

## Features

- Responsive Apple-inspired hero section
- Apple Watch Series 10, Ultra 2, and SE options
- Multiple case sizes and band selections
- Health, fitness, and smartwatch feature cards
- Scroll progress indicator and floating animations
- Demo checkout and order summary
- Card, UPI, and cash-on-delivery form options
- Client-side form validation
- Demo coupon code support
- Simulated payment processing and order confirmation
- Contact page for the project developer

## Project Structure

```text
.
├── Main        # Google Colab/Python source containing the complete page
└── README.md
```

## Run in Google Colab

1. Open Google Colab.
2. Upload `Main`.
3. Run the complete cell.
4. The script generates `apple-watch-project.html` and displays the page in an embedded iframe.

The source imports the following services through CDN:

- Tailwind CSS
- Font Awesome
- Google Fonts
- Picsum placeholder images

An internet connection is required.

## Run Directly in a Browser

If `apple-watch-project.html` has been generated, open it directly in a modern browser:

```bash
python3 -m http.server 8000
```

Then visit `https://agent-6b254f5e23d8e869e8--mehakssrr-landing-demo.netlify.app/`.

> This is a frontend demonstration only. It does not process real payments or store submitted personal information.

## Demo Checkout

Use the **Buy** or **Buy Now** buttons to open the checkout page. Demo coupon code:


The coupon applies a 10% discount to the order.
