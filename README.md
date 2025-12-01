import React, { useState } from "react";

// Admin Panel for Cleaning Company
// Features: Bookings, Cleaners, Clients, Services, Payments, Dashboard

export default function CleaningAdmin() {
  const [route, setRoute] = useState("dashboard");
  const [query, setQuery] = useState("");

  const [cleaners, setCleaners] = useState([
    { id: 1, name: "Aisha", phone: "0501234567", status: "Available" },
    { id: 2, name: "John", phone: "0589988776", status: "On Job" }
  ]);

  const [clients, setClients] = useState([
    { id: 1, name: "Omar", phone: "0557788990", location: "Dubai Marina" },
    { id: 2, name: "Fatima", phone: "0523344556", location: "Business Bay" }
  ]);

  const [bookings, setBookings] = useState([
    { id: 1, client: "Omar", cleaner: "Aisha", date: "2025-12-05", status: "Scheduled" },
    { id: 2, client: "Fatima", cleaner: "John", date: "2025-12-06", status: "In Progress" }
  ]);

  const filteredBookings = bookings.filter(b => {
    const q = query.toLowerCase();
    return (
      b.client.toLowerCase().includes(q) ||
      b.cleaner.toLowerCase().includes(q) ||
      b.status.toLowerCase().includes(q)
    );
  });

  return (
    <div className="min-h-screen flex bg-gray-50">
      {/* Sidebar */}
      <aside className="w-64 bg-white border-r p-6">
        <h1 className="text-xl font-bold mb-6">Cleaning Admin</h1>

        <nav className="space-y-2">
          {[
            "dashboard",
            "bookings",
            "cleaners",
            "clients",
            "services",
            "payments",
            "settings"
          ].map(r => (
            <button
              key={r}
              onClick={() => setRoute(r)}
              className={`w-full text-left px-3 py-2 rounded capitalize ${route === r ? "bg-indigo-50" : "hover:bg-gray-100"}`}
            >
              {r}
            </button>
          ))}
        </nav>
      </aside>

      {/* Main */}
      <main className="flex-1 p-8">
        <header className="flex items-center justify-between mb-6">
          <h2 className="text-2xl font-semibold capitalize">{route}</h2>
          <input
            value={query}
            onChange={e => setQuery(e.target.value)}
            className="border rounded px-3 py-2"
            placeholder="Search bookings, clients, cleaners..."
          />
        </header>

        {/* Dashboard */}
        {route === "dashboard" && (
          <div>
            <div className="grid grid-cols-3 gap-4 mb-6">
              <div className="bg-white p-4 rounded shadow">
                <div className="text-sm text-gray-500">Total Bookings</div>
                <div className="text-2xl font-bold">{bookings.length}</div>
              </div>
              <div className="bg-white p-4 rounded shadow">
                <div className="text-sm text-gray-500">Active Cleaners</div>
                <div className="text-2xl font-bold">{cleaners.filter(c => c.status === "Available").length}</div>
              </div>
              <div className="bg-white p-4 rounded shadow">
                <div className="text-sm text-gray-500">Clients</div>
                <div className="text-2xl font-bold">{clients.length}</div>
              </div>
            </div>

            <div className="bg-white p-4 rounded shadow">
              <h3 className="font-semibold mb-3">Upcoming Bookings</h3>
              <ul className="text-sm text-gray-700 space-y-2">
                {bookings.map(b => (
                  <li key={b.id}>{b.date} — {b.client} with {b.cleaner} ({b.status})</li>
                ))}
              </ul>
            </div>
          </div>
        )}

        {/* Bookings */}
        {route === "bookings" && (
          <div className="bg-white p-4 rounded shadow">
            <h3 className="font-semibold mb-4">Bookings</h3>

            <table className="w-full table-auto">
              <thead>
                <tr className="text-left text-sm text-gray-500">
                  <th className="py-2">Client</th>
                  <th className="py-2">Cleaner</th>
                  <th className="py-2">Date</th>
                  <th className="py-2">Status</th>
                  <th className="py-2">Actions</th>
                </tr>
              </thead>
              <tbody>
                {filteredBookings.map(b => (
                  <tr key={b.id} className="border-t">
                    <td className="py-3">{b.client}</td>
                    <td className="py-3">{b.cleaner}</td>
                    <td className="py-3">{b.date}</td>
                    <td className="py-3">{b.status}</td>
                    <td className="py-3">
                      <button className="px-2 py-1 border rounded mr-2">Edit</button>
                      <button className="px-2 py-1 border rounded">Cancel</button>
                    </td>
                  </tr>
                ))}
              </tbody>
            </table>
          </div>
        )}

        {/* Cleaners */}
        {route === "cleaners" && (
          <div className="bg-white p-4 rounded shadow">
            <h3 className="font-semibold mb-4">Cleaners</h3>
            <ul className="space-y-3 text-gray-700">
              {cleaners.map(c => (
                <li key={c.id} className="border p-3 rounded flex justify-between">
                  <span>{c.name} — {c.phone} ({c.status})</span>
                  <button className="px-2 py-1 border rounded">Edit</button>
                </li>
              ))}
            </ul>
          </div>
        )}

        {/* Clients */}
        {route === "clients" && (
          <div className="
