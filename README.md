# import React, { useState } from 'react'

// Magic Farmers — Single-file React mockup (TailwindCSS classes used)
// How to use:
// 1) Add this file to a React project (e.g. create-react-app or Next.js).
// 2) Ensure TailwindCSS is configured (or swap classes for your CSS).
// 3) Replace placeholder images with your product images and link real data.

export default function MagicFarmersMockup() {
  const [ageVerified, setAgeVerified] = useState(false)
  const [cartOpen, setCartOpen] = useState(false)
  const [selected, setSelected] = useState(null)

  const products = [
    { id: 1, name: 'Crazy Dog', price: '€26.00/g', tag: 'Flower', strain: '50% Magic Sauce', img: '' },
    { id: 2, name: 'Gorilla Cookies', price: '€16.00/g', tag: 'Flower', strain: '50% Magic Sauce', img: '' },
    { id: 3, name: 'Yoda Ice Cream', price: '€18.00/g', tag: 'Flower', strain: '50% Magic Sauce', img: '', stocked: false },
    { id: 4, name: '2ml PUFF - Blueberry Mojito', price: '€14.40', tag: 'Vape', img: '' },
    { id: 5, name: 'Marrakesh Dream (Hash)', price: '€12.50/g', tag: 'Hash', img: '' },
    { id: 6, name: 'London Lobster', price: '€27.50/g', tag: 'Flower', strain: '50% Magic Sauce', img: '' }
  ]

  return (
    <div className="min-h-screen bg-[#0b0b0b] text-gray-200 font-sans">
      {/* Top navigation */}
      <header className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
        <div className="flex items-center gap-4">
          <div className="w-12 h-12 rounded-full bg-gradient-to-br from-green-400 to-emerald-600 flex items-center justify-center text-black font-bold">MF</div>
          <div>
            <h1 className="text-xl font-extrabold tracking-wide">Magic Farmers</h1>
            <p className="text-xs text-gray-400">Magic Sauce Collection</p>
          </div>
        </div>

        <nav className="hidden md:flex items-center gap-6 text-sm">
          <a className="hover:text-white">Home</a>
          <a className="hover:text-white">Shop</a>
          <a className="hover:text-white">About</a>
          <a className="hover:text-white">Wholesale</a>
          <button onClick={() => setCartOpen(!cartOpen)} className="bg-green-500 text-black px-3 py-2 rounded-md font-semibold">Cart</button>
        </nav>

        <div className="md:hidden">
          <button onClick={() => setCartOpen(!cartOpen)} className="bg-green-500 text-black px-3 py-2 rounded-md">Cart</button>
        </div>
      </header>

      {/* Hero */}
      <section className="max-w-6xl mx-auto px-6 py-12 grid md:grid-cols-2 gap-8 items-center">
        <div>
          <h2 className="text-4xl md:text-5xl font-black leading-tight">
            Urban-grown. Neon-ready.
            <br />
            Discover the <span className="text-green-400">Magic Sauce</span> collection
          </h2>
          <p className="mt-4 text-gray-400 max-w-xl">Premium curated flowers, hash and vape products — sliced, graded and packaged for quality. Shop wholesale or retail, and contact us on WhatsApp for quick orders.</p>

          <div className="mt-6 flex gap-3">
            <a className="bg-green-400 text-black px-5 py-3 rounded-lg font-semibold">Shop Now</a>
            <a className="border border-gray-700 px-5 py-3 rounded-lg text-gray-300">Learn More</a>
          </div>

          <div className="mt-6 flex gap-4 text-xs text-gray-400">
            <div className="bg-gray-900 px-3 py-2 rounded">
              <strong>Wholesale</strong>
              <div className="text-xs">MOQ: 25 units</div>
            </div>
            <div className="bg-gray-900 px-3 py-2 rounded">
              <strong>Fast Contact</strong>
              <div className="text-xs">WhatsApp enabled</div>
            </div>
          </div>
        </div>

        {/* Visual card with neon effect */}
        <div className="relative">
          <div className="h-72 md:h-96 rounded-2xl overflow-hidden bg-gradient-to-br from-[#0f1724] to-[#051019] border border-gray-800 shadow-2xl">
            <div className="absolute inset-0 flex items-center justify-center pointer-events-none">
              <div className="text-center">
                <div className="text-6xl md:text-8xl font-black text-transparent bg-clip-text bg-gradient-to-r from-green-300 to-purple-500">MAGIC</div>
                <div className="mt-2 text-sm text-gray-400">Sauce — curated by Magic Farmers</div>
              </div>
            </div>
          </div>

          <div className="absolute -bottom-6 left-6 flex gap-3">
            <div className="w-20 h-28 rounded-xl bg-gray-800 border border-gray-700 flex items-end justify-center p-2">Img</div>
            <div className="w-20 h-28 rounded-xl bg-gray-800 border border-gray-700 flex items-end justify-center p-2">Img</div>
            <div className="w-20 h-28 rounded-xl bg-gray-800 border border-gray-700 flex items-end justify-center p-2">Img</div>
          </div>
        </div>
      </section>

      {/* Filter bar */}
      <section className="max-w-6xl mx-auto px-6 py-8">
        <div className="flex items-center justify-between mb-6">
          <h3 className="text-2xl font-bold">Shop the Catalog</h3>
          <div className="flex items-center gap-3">
            <select className="bg-gray-900 border border-gray-800 px-3 py-2 rounded">
              <option>All categories</option>
              <option>Flowers</option>
              <option>Vapes</option>
              <option>Hash</option>
            </select>
            <input className="bg-gray-900 border border-gray-800 px-3 py-2 rounded" placeholder="Search strains" />
          </div>
        </div>

        {/* Products grid */}
        <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-6">
          {products.map(p => (
            <article key={p.id} className="bg-[#0e0e0e] border border-gray-800 rounded-xl p-4 relative hover:scale-[1.01] transition">
              <div className={`h-44 rounded-lg bg-gradient-to-br from-gray-800 to-gray-700 flex items-center justify-center ${!p.stocked ? 'opacity-60' : ''}`}>
                {/* Placeholder product image block - replace with <img src=.../> */}
                <div className="text-center">
                  <div className="text-lg font-bold">{p.name}</div>
                  <div className="text-xs text-gray-400 mt-1">{p.strain || p.tag}</div>
                </div>
              </div>

              <div className="mt-4 flex items-center justify-between">
                <div>
                  <div className="text-sm font-semibold">{p.price}</div>
                  <div className="text-xs text-gray-400">{p.tag}</div>
                </div>

                <div className="flex gap-2">
                  <button onClick={() => setSelected(p)} className="px-3 py-2 bg-transparent border border-gray-700 rounded text-sm">Details</button>
                  <button disabled={!p.stocked} className={`px-3 py-2 rounded text-sm font-semibold ${p.stocked === false ? 'bg-gray-600 text-gray-300' : 'bg-green-400 text-black'}`}>Add</button>
                </div>
              </div>

              {!p.stocked && (
                <div className="absolute top-4 left-4 bg-red-600 text-white px-2 py-1 text-xs font-bold rounded">OUT OF STOCK</div>
              )}
            </article>
          ))}
        </div>
      </section>

      {/* Footer */}
      <footer className="mt-12 border-t border-gray-800 pt-8 pb-12">
        <div className="max-w-6xl mx-auto px-6 grid md:grid-cols-3 gap-6">
          <div>
            <h4 className="font-bold text-lg">Magic Farmers</h4>
            <p className="text-gray-400 text-sm mt-2">Premium cannabis derivatives and curated extracts. Wholesale & retail — contact us for pricing.</p>
          </div>

          <div>
            <h5 className="font-semibold">Quick links</h5>
            <ul className="mt-3 text-sm text-gray-400 space-y-2">
              <li>Shop</li>
              <li>About</li>
              <li>Wholesale</li>
              <li>Contact</li>
            </ul>
          </div>

          <div>
            <h5 className="font-semibold">Contact</h5>
            <div className="mt-3 text-sm text-gray-400">WhatsApp: <span className="text-white">+00 000 000 000</span></div>
            <div className="mt-2 text-sm text-gray-400">Email: <span className="text-white">sales@magic-farmers.com</span></div>
          </div>
        </div>

        <div className="max-w-6xl mx-auto px-6 mt-8 text-center text-xs text-gray-600">© Magic Farmers — crafted with ⚡</div>
      </footer>

      {/* Selected product modal (simple) */}
      {selected && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/60" onClick={() => setSelected(null)}>
          <div className="bg-[#0b0b0b] p-6 rounded-2xl max-w-md w-full" onClick={e => e.stopPropagation()}>
            <div className="flex justify-between items-start">
              <div>
                <h3 className="text-xl font-bold">{selected.name}</h3>
                <div className="text-sm text-gray-400">{selected.strain || selected.tag}</div>
              </div>
              <div className="text-sm font-semibold">{selected.price}</div>
            </div>

            <p className="mt-4 text-gray-300 text-sm">Full description goes here. Replace this text with the lab results, terpene profile, and notes about aroma and effects.</p>

            <div className="mt-6 flex gap-3">
              <button className="bg-green-400 text-black px-4 py-2 rounded font-semibold">Add to cart</button>
              <a className="ml-auto text-sm text-green-300 font-semibold" href="#">Order via WhatsApp</a>
            </div>
          </div>
        </div>
      )}

      {/* Age verification popup */}
      {!ageVerified && (
        <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/70">
          <div className="bg-[#0c0c0c] p-6 rounded-xl border border-gray-800 max-w-sm text-center">
            <h4 className="text-xl font-bold">Are you 18+?</h4>
            <p className="mt-2 text-gray-400 text-sm">This site contains products intended for adults. Please confirm your age to continue.</p>
            <div className="mt-4 flex gap-3 justify-center">
              <button onClick={() => setAgeVerified(true)} className="bg-green-400 text-black px-4 py-2 rounded font-semibold">Yes — Enter</button>
              <button onClick={() => alert('You must be 18+ to enter.')} className="bg-gray-800 text-gray-300 px-4 py-2 rounded">No</button>
            </div>
          </div>
        </div>
      )}
    </div>
  )
}
