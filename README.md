# funky
import { useState } from "react";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent } from "@/components/ui/card";
import { Textarea } from "@/components/ui/textarea";
import { Tabs, TabsList, TabsTrigger, TabsContent } from "@/components/ui/tabs";
import { useChat } from "ai/react";

export default function AdventureToursWebsite() {
  const [form, setForm] = useState({ name: "", email: "", message: "" });
  const { messages, input, handleInputChange, handleSubmit } = useChat({ api: "/api/chat" });

  return (
    <div className="p-4 space-y-6">
      <header className="text-center space-y-2">
        <h1 className="text-4xl font-bold">Adventure Tours & Travels</h1>
        <p className="text-lg">Your one-stop destination for Tours, Visas, Flights, and Travel Education</p>
      </header>
      <section className="grid grid-cols-1 md:grid-cols-2 gap-4">
        <Card>
          <CardContent className="space-y-2 p-4">
            <h2 className="text-xl font-semibold">🌍 Our Services</h2>
            <ul className="list-disc list-inside text-sm">
              <li>Haj & Umrah Tour</li>
              <li>Medical & Honeymoon Tours</li>
              <li>Business, Leisure, and Educational Tours</li>
              <li>All types of Visa services</li>
              <li>Flight Tickets & Hotel Bookings</li>
              <li>Modified International & Domestic Packages</li>
              <li>Passport services & Attestations</li>
            </ul>
          </CardContent>
        </Card>
        <Card>
          <CardContent className="space-y-2 p-4">
            <h2 className="text-xl font-semibold">🎓 School of Travel & Tourism</h2>
            <ul className="list-disc list-inside text-sm">
              <li>Diploma in Air Ticketing</li>
              <li>Diploma in CRS/Online Ticketing</li>
              <li>Diploma in Airport Ground Handling</li>
              <li>Advance Diploma in Travel Business Management</li>
              <li>Diploma in Personality Development</li>
            </ul>
          </CardContent>
        </Card>
      </section>
      <section>
        <h2 className="text-2xl font-semibold text-center">🌐 Featured Tour Packages</h2>
        <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4 mt-4">
          {[
            "Masjid e Aqsa Tour",
            "Turkey Business/Leisure Tour",
            "Umrah Tour",
            "China Business Tour",
            "Dubai Business/Leisure Tour",
            "Hajj Tour",
            "Singapore-Malaysia-Thailand-Japan Tour",
            "Uzbekistan-Kazakhstan Tour",
            "Azerbaijan Tour",
            "Baghdad Tour",
            "Vietnam Tour",
            "Qatar Leisure Tour",
          ].map((tour) => (
            <Card key={tour}>
              <CardContent className="p-4 space-y-2">
                <h3 className="text-lg font-medium">{tour}</h3>
                <Button variant="outline" asChild>
                  <a href="https://wa.me/" target="_blank">Contact Agent via WhatsApp</a>
                </Button>
              </CardContent>
            </Card>
          ))}
        </div>
      </section>
      <section className="mt-6">
        <h2 className="text-2xl font-semibold text-center">🤖 Travel Assistant Chatbot</h2>
        <div className="max-w-xl mx-auto border p-4 rounded-xl">
          <div className="h-64 overflow-y-auto space-y-2 text-sm">
            {messages.map((m) => (
              <div key={m.id} className="p-2 rounded bg-gray-100">
                <strong>{m.role === "user" ? "You" : "Bot"}:</strong> {m.content}
              </div>
            ))}
          </div>
          <form onSubmit={handleSubmit} className="flex gap-2 mt-2">
            <Input value={input} onChange={handleInputChange} placeholder="Ask about visa requirements..." />
            <Button type="submit">Send</Button>
          </form>
        </div>
      </section>
      <section className="mt-6">
        <h2 className="text-2xl font-semibold text-center">📩 Contact Us</h2>
        <form
          className="max-w-xl mx-auto space-y-4"
          onSubmit={(e) => {
            e.preventDefault();
            alert("Thank you! We'll get back to you soon.");
          }}
        >
          <Input placeholder="Your Name" required value={form.name} onChange={(e) => setForm({ ...form, name: e.target.value })} />
          <Input type="email" placeholder="Your Email" required value={form.email} onChange={(e) => setForm({ ...form, email: e.target.value })} />
          <Textarea placeholder="Your Message" required value={form.message} onChange={(e) => setForm({ ...form, message: e.target.value })} />
          <Button type="submit" className="w-full">Submit</Button>
        </form>
      </section>
      <footer className="text-center text-sm mt-8">
        <p>© 2025 Adventure Tours & Travels. All rights reserved.</p>
        <p>
          Need help?{" 
