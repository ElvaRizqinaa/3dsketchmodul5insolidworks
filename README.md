# 3dsketchmodul5insolidworks
Proyek ini berisi kumpulan desain pemodelan 3D yang dikembangkan menggunakan perangkat lunak SolidWorks sebagai bagian dari tugas mata kuliah CAD/CAM. Fokus utama proyek ini adalah presisi geometris, manipulasi fitur desain, dan analisis properti massa berdasarkan spesifikasi material tertentu.

## 🛠️ Fitur dan Spesifikasi Teknis
Desain dikembangkan dengan standar teknis yang ketat untuk memastikan akurasi hasil simulasi:
* **Sistem Satuan**: Seluruh model menggunakan unit sistem **MMGS** (millimeter, gram, second).
* **Presisi**: Pengaturan angka desimal ditetapkan pada **2 angka desimal** untuk menjamin akurasi dimensi.
* **Material & Densitas**:
    * **Aluminium 1060 Alloy**: Digunakan pada *Part Widget* dengan densitas sebesar $0.0027~g/mm^3$.
    * **Cast Stainless Steel**: Digunakan pada *Part Connector* dengan densitas sebesar $0.0077~g/mm^3$.
    * **Parameter Variabel**: Implementasi parameter variabel $A$, $B$, dan $C$ untuk memudahkan modifikasi desain secara dinamis.

## 📂 Struktur Desain
Proyek ini mencakup beberapa tahap pengembangan desain, antara lain:
1.  **Part Widget**: Pemodelan awal dengan fitur *fillet* radius besar ($R50$) dan lubang poros $\phi 15$.
2.  **Iterasi Part Widget**: Modifikasi geometri menggunakan fitur *extruded cut* untuk membentuk struktur "C" dan penambahan kantong (*pocket*) pada sisi samping.
3.  **Part Connector**: Pemodelan struktur simetris menggunakan prinsip *revolve* atau *loft* dengan detail potongan *Section F-F* dan *Detail G*.

## 🚀 Metodologi Pengerjaan
Pengerjaan desain ini mengikuti alur kerja *Computer-Aided Design* yang sistematis:
* **Sketching**: Pembuatan profil 2D berdasarkan pandangan atas, depan, dan samping.
* **Feature Modeling**: Penggunaan instruksi *Extrude*, *Boss*, *Cut*, serta fitur modifikasi seperti *Chamfer* 45° dan *Fillet*.
* **Validation**: Melakukan evaluasi massa total objek (*Mass Properties*) dengan batas toleransi sebesar **1%** dari nilai target yang ditentukan.

---

**Kontributor:**
Elva Rizqina Khoirun Nisa  
*Teknologi Rekayasa Otomasi - Universitas Diponegoro*
