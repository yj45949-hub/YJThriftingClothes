# YJThriftingClothes
· typescript
import React from "react";
import { Card, CardContent } from "@/components/ui/card";
import { Button } from "@/components/ui/button";
import { motion } from "framer-motion";

export default function YJThriftingClothes() {
  return (
    <div className="min-h-screen bg-black text-white p-6">
      {/* Header */}
      <header className="flex justify-between items-center mb-10">
        <h1 className="text-2xl font-bold">YJThriftingClothes</h1>
        <nav className="space-x-4">
          <a href="#shop">Shop</a>
          <a href="#about">About</a>
          <a href="#contact">Contact</a>
        </nav>
      </header>

      {/* Hero Section */}
      <section className="text-center mb-16">
        <motion.h2
          initial={{ opacity: 0, y: 20 }}
          animate={{ opacity: 1, y: 0 }}
          className="text-4xl font-bold mb-4"
        >
          Thrifted Fashion, Premium Style
        </motion.h2>
        <p className="text-gray-400 mb-6">
          Unique, affordable, and sustainable clothing curated just for you.
        </p>
        <Button className="rounded-2xl px-6 py-2">Shop Now</Button>
      </section>

      {/* Products Section */}
      <section id="shop" className="grid md:grid-cols-3 gap-6 mb-16">
        {["Vintage Jacket", "Oversized Hoodie", "Denim Jeans"].map((item, i) => (
          <Card key={i} className="bg-gray-900 rounded-2xl shadow-lg">
            <CardContent className="p-4">
              <div className="h-40 bg-gray-700 rounded-xl mb-4" />
              <h3 className="text-lg font-semibold">{item}</h3>
              <p className="text-gray-400">₹999</p>
              <Button className="mt-3 w-full rounded-xl">Buy Now</Button>
            </CardContent>
          </Card>
        ))}
      </section>

      {/* About Section */}
      <section id="about" className="mb-16 text-center">
        <h2 className="text-3xl font-bold mb-4">About Us</h2>
        <p className="text-gray-400 max-w-xl mx-auto">
          YJThriftingClothes brings you handpicked thrift fashion that is stylish,
          budget-friendly, and eco-conscious. Every piece tells a story.
        </p>
      </section>

      {/* Contact Section */}
      <section id="contact" className="text-center">
        <h2 className="text-3xl font-bold mb-4">Contact Us</h2>
        <p className="text-gray-400 mb-4">Reach us on Instagram or WhatsApp</p>
        <div className="space-x-4">
          <Button className="rounded-xl">Instagram</Button>
          <Button className="rounded-xl">WhatsApp</Button>
        </div>
      </section>

      {/* Footer */}
      <footer className="text-center mt-16 text-gray-500">
        © {new Date().getFullYear()} YJThriftingClothes
      </footer>
    </div>
  );
}

I’ve created a clean, modern website design for YJThriftingClothes in the canvas.

Here’s what it includes:

Dark aesthetic (matches thrift/streetwear vibe)

Hero section with branding

Product showcase cards

About section

Contact buttons (Instagram + WhatsApp)

Smooth animations

What you can do next:
Replace product names, prices, and images

Add real links (Instagram/WhatsApp)

Connect it to a backend or payment system

Deploy it using platforms like Vercel or Netlify

If you want, I can upgrade this with:

🛒 Add to cart + checkout

📸 Real product image gallery

🔐 Admin panel to upload clothes

📱 Mobile-first premium UI

🌐 Convert to simple HTML (no React)
