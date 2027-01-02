# Character Mascots, Empty States & Illustrated Icon Shells

Reference guide merged from `character-illustration-motion` for designing, illustrating, animating, and integrating character mascots, status illustrations (empty state, success, error), motion micro-interactions, and stylized menu icon shells in Flutter and web superapps. Emphasizes anti-slop vector rigging (`CustomPainter`/SVG), culturally grounded storytelling (e.g. P-Go SuperApp — Paninggaran & Pekalongan rural lifeline), and 60–120fps physics-based micro-interactions.

---

## 1. Identitas Karakter: *"Si Pego"* & Roster Sahabat Warga Paninggaran

Untuk membangun kedekatan emosional (*emotional engagement*) dan transparansi yang menumbuhkan rasa percaya warga pedesaan, P-Go mengusung sistem karakter terpadu:

### A. Maskot Utama: *"Si Pego"* (The Agile Shield)
- **Konsep:** Sosok sahabat antropomorfik berwujud perisai dinamis dengan mata ekspresif dan helm pelindung bertunas daun teh Paninggaran hijau.
- **Peran:** Pemandu tur (*onboarding guide*), validator keamanan transaksi (*security guard*), dan pembawa kabar gembira (*points/rewards celebration*).

### B. Roster 5 Karakter Vertikal Layanan
1. **Bang P-Ride (Driver Gesit):** Jaket Teal `#0D9488`, helm putih berlogo perisai, ramah, siap melintasi rute perbukitan Paninggaran–Kajen–Pekalongan.
2. **Bu Siti P-Food (Mitra Kuliner):** Celemek hijau zamrud, membawa nampan makanan khas Pantura dengan senyum hangat.
3. **Pak Tukang P-Jasa (Mitra Tukang):** Mengenakan rompi kerja saku dengan meteran kayu jati, melambangkan keahlian dan kejujuran.
4. **Mas Rangga P-Net (Teknisi Desa):** Membawa perangkat router & kabel optik, simbol kemandirian internet pedesaan.
5. **Pak Agen PO Bus (Tiket Antarkota):** Seragam rapi bertopi agen, memegang struk tiket thermal resmi.

---

## 2. Aturan Konstruksi & Anatomi Karakter (Anti-Slop Vector)

1. **Rasio Anatomi Proporsional (`1 : 2.2`):**
   - Kepala : Tubuh berbanding `1 : 2.2` (gaya semi-chibi hangat, ramah untuk orang tua dan anak muda).
   - Hindari figur kartun realistis yang kaku atau karakter 3D glossy murahan (zero AI-slop).
2. **Geometri Bersih & Scalable:**
   - Bentuk dasar dibangun dari lingkaran sempurna, kapsul (pill), dan kurva bezier halus (*squircle*).
   - Stroke outline konsisten: `1.5px – 2.0px` menggunakan warna jangkar gelap (`#0F172A` / `AppColors.textDark`).
3. **Palet Warna Terpadu (Single Source of Truth):**
   - **Warna Identitas Utama:** Brand Teal Paninggaran (`#0D9488`), Forest Pine (`#0F766E`), Fresh Emerald (`#16A34A`).
   - **Warna Kulit Hangat Tropis:** `#FDDCB5` (highlight) dan `#F6B88F` (base).
   - **Aksen Fungsional:** Gold Reward (`#F59E0B`), Alert Error (`#EF4444`), Info Blue (`#0284C7`).

---

## 3. Motion Matrix & Status Interaksi (Micro-Interactions)

Karakter ilustrasi hadir dalam 5 matriks ekspresi UI (selalu hormati `MediaQuery.disableAnimationsOf(context)` / `prefers-reduced-motion: reduce` dan bungkus loop di `RepaintBoundary`):

| Status UI | Ekspresi Karakter | Gerak / Animasi | Penempatan di Aplikasi |
| :--- | :--- | :--- | :--- |
| **Onboarding & Welcome** | Melambaikan tangan, senyum lebar | Floating bobbing lembut (`1800ms` loop, `±4px`) | Layar pembuka & Onboarding |
| **Transaksi Sukses** | Bersorak / melompat riang, konfeti | Scale bounce `Curves.easeOutBack` (`400ms`) | Pembayaran P-Pay, Booking Sukses |
| **Pencarian Driver/Tukang** | Memantau radar / motor melaju | Loop horizontal breathing (`1200ms`) | Status pelacakan order aktif |
| **Empty State (Kosong)** | Menatap ramah dengan gestur mengajak | Fade-in translasi lembut (`300ms`) | Riwayat kosong, Keranjang kosong |
| **Error / Sinyal Hilang** | Memegang payung / memeriksa kabel | Shaking kepala ringan (`400ms` single) | Tidak ada sinyal, Gagal bayar |

---

## 4. Ikon Menu Berkarakter (Icon Grid System)

Ikon menu pada beranda (`CustomerHomeScreen`) menerapkan sistem **Icon Shell Berkarakter**:
1. **Wadah (Container):** Kotak beradius melengkung `BorderRadius.circular(16)` dengan ukuran tap target minimal `54x54px`.
2. **Latar Belakang:** Tint warna ~10% lembut berbasis fungsi layanan (misal Teal Tint `#F0FDFA` untuk P-Ride, Amber Tint `#FFFBEB` untuk P-Food, Indigo Tint `#EEF2FF` untuk P-Net).
3. **Elemen Vektor:** Ikon vektor Material 3 atau siluet karakter 2-warna kontras tinggi yang jelas terbaca di bawah terik sinar matahari pedesaan.
4. **Label Teks:** Bold `12px` Inter berdaya kontras tinggi (`#0F172A`).

---

## 5. Implementasi Flutter: Widget Karakter Vektor Instan

```dart
import 'package:flutter/material.dart';
import '../../core/constants/app_colors.dart';

enum CharacterMood { welcome, success, searching, empty, error }

/// Komponen Karakter Maskot Vektor P-Go
class PGoCharacterWidget extends StatelessWidget {
  final CharacterMood mood;
  final double size;

  const PGoCharacterWidget({
    super.key,
    required this.mood,
    this.size = 120,
  });

  @override
  Widget build(BuildContext context) {
    return RepaintBoundary(
      child: SizedBox(
        width: size,
        height: size,
        child: CustomPaint(
          painter: _PGoMascotPainter(mood: mood),
        ),
      ),
    );
  }
}

class _PGoMascotPainter extends CustomPainter {
  final CharacterMood mood;
  const _PGoMascotPainter({required this.mood});

  @override
  void paint(Canvas canvas, Size size) {
    final w = size.width;
    final h = size.height;

    final bodyPaint = Paint()
      ..color = AppColors.brand
      ..style = PaintingStyle.fill;

    final shieldPath = Path()
      ..moveTo(w * 0.5, h * 0.15)
      ..cubicTo(w * 0.8, h * 0.18, w * 0.85, h * 0.35, w * 0.82, h * 0.60)
      ..cubicTo(w * 0.78, h * 0.80, w * 0.5, h * 0.95, w * 0.5, h * 0.95)
      ..cubicTo(w * 0.5, h * 0.95, w * 0.22, h * 0.80, w * 0.18, h * 0.60)
      ..cubicTo(w * 0.15, h * 0.35, w * 0.2, h * 0.18, w * 0.5, h * 0.15);
    canvas.drawPath(shieldPath, bodyPaint);

    final eyePaint = Paint()..color = Colors.white;
    canvas.drawCircle(Offset(w * 0.38, h * 0.42), w * 0.08, eyePaint);
    canvas.drawCircle(Offset(w * 0.62, h * 0.42), w * 0.08, eyePaint);

    final pupilPaint = Paint()..color = const Color(0xFF0F172A);
    canvas.drawCircle(Offset(w * 0.40, h * 0.42), w * 0.04, pupilPaint);
    canvas.drawCircle(Offset(w * 0.60, h * 0.42), w * 0.04, pupilPaint);

    final smilePaint = Paint()
      ..color = Colors.white
      ..style = PaintingStyle.stroke
      ..strokeWidth = w * 0.04
      ..strokeCap = StrokeCap.round;

    final smilePath = Path()
      ..moveTo(w * 0.38, h * 0.58)
      ..quadraticBezierTo(w * 0.5, h * 0.68, w * 0.62, h * 0.58);
    canvas.drawPath(smilePath, smilePaint);
  }

  @override
  bool shouldRepaint(covariant _PGoMascotPainter oldDelegate) =>
      oldDelegate.mood != mood;
}
```
