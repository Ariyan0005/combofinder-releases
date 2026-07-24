# ComboFinder Changelog

## v1.0.1 — 2026-07-24

### ✨ New Features
- **ISP & Pinout — Brand & Model Management**: ISP & Pinout admin page-এ সরাসরি **Add Brand** ও **Add Model** বাটন যোগ হয়েছে। আলাদা পেজে যাওয়া ছাড়াই brand/model CRUD সম্ভব।
- **ISP Pinout — Dropdown Selects**: Add Pinout ফর্মে brand ও model এখন free-text input-এর বদলে managed dropdown থেকে select করতে হয়।
- **Auto-seed Default Categories**: Server startup-এ `display`, `battery`, `isp` category না থাকলে automatically তৈরি হয়।

### 🐛 Bug Fixes
- **Inventory — Currency Display**: সব currency-র জন্য সঠিক formatting — RTL ও multi-char symbol (৳, د.إ, RM, ₦ ইত্যাদি) এখন `৳20K`, `RM1.5K` এভাবে দেখায়।
- **Inventory — Category-wise Stock Value**: Category tab select করলে Stock Value card শুধু ওই category-র মোট মান দেখায়। "All" select করলে পুরো total দেখায়।
- **Compatibility Dropdown — ISP & Pinout Hidden**: Compatibility search page-এর dropdown থেকে ISP & Pinout entry সরানো হয়েছে কারণ এর জন্য আলাদা dedicated page রয়েছে।

### 🎨 Design
- সম্পূর্ণ নতুন UI/UX — আগের ডিজাইনের তুলনায় আমূল পরিবর্তন।

---

## v1.0 — Initial Release
