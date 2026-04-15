# John-David-outdoor

import { Card, CardContent } from "@/components/ui/card"
import { Button } from "@/components/ui/button"
import { Leaf, Flower2, Home } from "lucide-react"
import { motion } from "framer-motion"

export default function OutdoorDesignPage() {
  return (
    <div className="min-h-screen bg-green-50 text-green-900">
      {/* Hero Section */}
      <section className="relative bg-gradient-to-r from-green-700 to-green-600 text-white"> 
        <div className="max-w-6xl mx-auto px-6 py-24 text-center">
          <motion.h1 
            initial={{ opacity: 0, y: 20 }}
            animate={{ opacity: 1, y: 0 }}
            transition={{ duration: 0.6 }}
            className="text-5xl font-bold mb-6">
            John & David’s Outdoor Living Designs
          </motion.h1>
          <p className="text-xl mb-8">Home scapes, outdoor flowering planters, and garden designs that bring beauty to life.</p>
          <Button size="lg" className="bg-white text-green-700 hover:bg-green-100">Schedule a Consultation</Button>
        </div>
      </section>

      {/* Services Section */}
      <section className="max-w-6xl mx-auto py-20 px-6 grid gap-8 md:grid-cols-3">
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6 text-center">
            <Home className="h-12 w-12 mx-auto mb-4 text-green-600" />
            <h2 className="text-2xl font-semibold mb-2">Home Scapes</h2>
            <p>Custom outdoor layouts that complement your home’s architecture and lifestyle.</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6 text-center">
            <Flower2 className="h-12 w-12 mx-auto mb-4 text-green-600" />
            <h2 className="text-2xl font-semibold mb-2">Flowering Planters</h2>
            <p>Seasonal and perennial planter designs with vibrant color and texture.</p>
          </CardContent>
        </Card>
        <Card className="rounded-2xl shadow-lg">
          <CardContent className="p-6 text-center">
            <Leaf className="h-12 w-12 mx-auto mb-4 text-green-600" />
            <h2 className="text-2xl font-semibold mb-2">Garden Design</h2>
            <p>Sustainable gardens designed for beauty, pollinators, and easy maintenance.</p>
          </CardContent>
        </Card>
      </section>

      {/* Gallery Section */}
      <section className="bg-white py-20">
        <div className="max-w-6xl mx-auto px-6">
          <h2 className="text-3xl font-bold mb-10 text-center">Our Design Style</h2>
          <div className="grid gap-6 md:grid-cols-3">
            <div className="bg-green-200 rounded-2xl h-56 flex items-center justify-center">Image Placeholder</div>
            <div className="bg-green-300 rounded-2xl h-56 flex items-center justify-center">Image Placeholder</div>
            <div className="bg-green-400 rounded-2xl h-56 flex items-center justify-center">Image Placeholder</div>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section className="bg-green-700 text-white py-20">
        <div className="max-w-4xl mx-auto px-6 text-center">
          <h2 className="text-3xl font-bold mb-4">Let’s Grow Something Beautiful</h2>
          <p className="mb-8">Serving homeowners with creative, practical outdoor designs.</p>
          <Button size="lg" className="bg-white text-green-700 hover:bg-green-100">Contact John & David</Button>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-green-900 text-green-100 py-6 text-center">
        <p>© {new Date().getFullYear()} John & David’s Outdoor Living Designs</p>
      </footer>
    </div>
  )
}
