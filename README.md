export default function LandingPageProdukDigital() {
  return (
    <div className="min-h-screen bg-gradient-to-b from-white to-orange-50 text-gray-800">
      {/* HERO SECTION */}
      <section className="px-6 py-20 max-w-7xl mx-auto grid md:grid-cols-2 gap-12 items-center">
        <div>
          <span className="inline-block bg-orange-100 text-orange-700 px-4 py-2 rounded-full text-sm font-semibold mb-6">
            Produk Digital Terlaris 2026
          </span>

          <h1 className="text-5xl md:text-6xl font-extrabold leading-tight mb-6">
            Ubah Skill Jadi <span className="text-orange-500">Penghasilan</span> dari Rumah
          </h1>

          <p className="text-lg text-gray-600 mb-8 leading-relaxed">
            Ribuan orang sudah mulai menghasilkan uang dari produk digital.
            Sekarang giliran Anda memiliki akses template, ebook, desain,
            dan strategi siap pakai untuk mulai jualan online lebih cepat.
          </p>

          <div className="flex flex-wrap gap-4">
            
            </button>
            <a href="http://lynk.id/alifad/RKeeraV" target="_blank">
  <button>Dapatkan Sekarang</button>
</a>

             </button>
            <a href="https://lynk.id/alifad" target="_blank">
  <button>Lihat toko</button>
          </div>

          <div className="mt-8 flex items-center gap-6 text-sm text-gray-500">
            <div>✔ Akses Selamanya</div>
            <div>✔ Bonus Update</div>
            <div>✔ Support Komunitas</div>
          </div>
        </div>

        <div className="relative">
          <div className="bg-white rounded-3xl shadow-2xl p-6 border border-orange-100">
            <img
              src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1200&auto=format&fit=crop"
              alt="Produk Digital"
              className="rounded-2xl w-full h-[420px] object-cover"
            />
          </div>

          <div className="absolute -bottom-6 -left-6 bg-white rounded-2xl shadow-lg px-5 py-4">
            <p className="font-bold text-xl">10.000+</p>
            <p className="text-sm text-gray-500">Pengguna Aktif</p>
          </div>
        </div>
      </section>

      {/* HOOK SECTION */}
      <section className="bg-orange-500 text-white py-16 px-6">
        <div className="max-w-5xl mx-auto text-center">
          <h2 className="text-4xl font-extrabold mb-6">
            “Kalau Orang Lain Bisa Jualan Digital,
            Kenapa Anda Tidak?”
          </h2>

          <p className="text-lg opacity-90 leading-relaxed max-w-3xl mx-auto">
            Banyak orang menunda karena merasa belum ahli.
            Padahal yang dibutuhkan bukan sempurna,
            tapi mulai dulu dengan sistem yang benar.
            Produk ini dibuat agar Anda bisa langsung praktek,
            bahkan jika baru mulai.
          </p>
        </div>
      </section>

      {/* BENEFIT SECTION */}
      <section className="py-20 px-6 max-w-7xl mx-auto">
        <div className="text-center mb-14">
          <h2 className="text-4xl font-bold mb-4">
            Apa yang Akan Anda Dapatkan?
          </h2>
          <p className="text-gray-600 text-lg">
            Semua yang Anda butuhkan untuk mulai jualan digital.
          </p>
        </div>

        <div className="grid md:grid-cols-3 gap-8">
          {[
            {
              title: "Template Siap Pakai",
              desc: "Tidak perlu mulai dari nol. Tinggal edit dan langsung gunakan.",
            },
            {
              title: "Strategi Marketing",
              desc: "Pelajari cara mendapatkan pembeli tanpa bingung mulai dari mana.",
            },
            {
              title: "Bonus Konten Viral",
              desc: "Ide konten yang membantu produk Anda lebih cepat dikenal.",
            },
          ].map((item, index) => (
            <div
              key={index}
              className="bg-white rounded-3xl shadow-lg p-8 border border-orange-100 hover:-translate-y-2 transition"
            >
              <div className="w-14 h-14 rounded-2xl bg-orange-100 flex items-center justify-center text-2xl mb-6">
                🚀
              </div>

              <h3 className="text-2xl font-bold mb-4">{item.title}</h3>
              <p className="text-gray-600 leading-relaxed">{item.desc}</p>
            </div>
          ))}
        </div>
      </section>

      {/* TESTIMONI */}
      <section className="bg-white py-20 px-6">
        <div className="max-w-6xl mx-auto">
          <div className="text-center mb-14">
            <h2 className="text-4xl font-bold mb-4">
              Mereka Sudah Membuktikannya
            </h2>
            <p className="text-gray-600 text-lg">
              Testimoni dari pengguna produk digital kami.
            </p>
          </div>

          <div className="grid md:grid-cols-3 gap-8">
            {[
              {
                name: "Rina",
                text: "Awalnya saya bingung jualan online. Setelah pakai template ini, order mulai masuk dalam 7 hari.",
              },
              {
                name: "Budi",
                text: "Materinya mudah dipahami dan langsung bisa dipraktekkan untuk bisnis digital.",
              },
              {
                name: "Salsa",
                text: "Worth it banget. Saya jadi punya penghasilan tambahan dari rumah.",
              },
            ].map((item, index) => (
              <div
                key={index}
                className="bg-orange-50 rounded-3xl p-8 shadow-sm"
              >
                <p className="text-gray-700 mb-6 leading-relaxed">
                  “{item.text}”
                </p>

                <div className="font-bold text-orange-600">{item.name}</div>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* CTA */}
      <section className="py-24 px-6 bg-gradient-to-r from-orange-500 to-orange-400 text-white text-center">
        <div className="max-w-4xl mx-auto">
          <h2 className="text-5xl font-extrabold mb-6">
            Mulai Hari Ini,
            Jangan Tunggu Sampai Ketinggalan
          </h2>

          <p className="text-xl opacity-90 mb-10 leading-relaxed">
            Semakin cepat Anda mulai,
            semakin cepat peluang penghasilan terbuka.
            Akses produk digital ini sekarang sebelum harga naik.
          </p>

          </button>
            <a href="http://lynk.id/alifad/RKeeraV/checkout" target="_blank">
  <button>BELI SEKARANG</button>

          <p className="mt-6 text-sm opacity-80">
            Garansi akses mudah • Bonus eksklusif • Support cepat
          </p>
        </div>
      </section>
    </div>
  );
}
