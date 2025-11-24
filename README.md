# 🏗️ Emlak Konut TrustChain (Güven Zinciri)

## 📌 Proje Özeti
Bu proje, büyük ölçekli konut sitelerinde aidat yönetimi ve tedarikçi ödemelerini (hakedişleri) şeffaflaştıran, manipülasyona kapalı **Blokzincir Tabanlı Bir Yönetim Sistemi**dir.

Amaç: Emlak Konut projelerinde site sakinleri ve yönetim arasındaki finansal güven sorununu teknolojimiz ile (Trustless Architecture) çözmektir.

## 💡 Temel Özellikler
* **Akıllı Emanet (Smart Escrow):** Toplanan aidatlar doğrudan harcanamaz. Havuzda kilitli kalır.
* **Koşullu Ödeme:** Örneğin "Asansör Bakım Ücreti", yetkili servis işi tamamlayıp sisteme kanıt (dijital onay veya IoT verisi) sunmadan serbest bırakılmaz.
* **Değiştirilemez Kayıtlar:** Geçmişe dönük hiçbir harcama silinemez veya değiştirilemez (Audit Trail).
* **Şeffaf İzleme:** Site sakinleri, toplanan fonun % kaçının güvenliğe, % kaçının peyzaja ayrıldığını anlık olarak blokzincir üzerinden doğrular.

## 🛠 Teknik Mimari (Tech Stack)
Projemiz **Ethereum (EVM)** uyumlu ağlar üzerinde çalışacak şekilde tasarlanmıştır.

### 1. Blockchain Katmanı
* **Dil:** Solidity (v0.8.19)
* **Framework:** Hardhat
* **Kontratlar:**
    * `DuesManager.sol`: Aidat toplama ve bakiye yönetimi.
    * `VendorEscrow.sol`: Tedarikçi hakedişlerinin kilitlendiği emanet sistemi.
    * `VotingGovernance.sol`: Yüksek tutarlı harcamalar için site sakini onay mekanizması.

### 2. Frontend (Kullanıcı Arayüzü)
* **Framework:** Next.js (React)
* **Web3 Kütüphanesi:** ethers.js
* **Cüzdan Entegrasyonu:** WalletConnect / Metamask.

### 3. Backend & Veri
* **Index:** The Graph
* **Depolama:** IPFS (Merkeziyetsiz dosya saklama).

## 📅 Yol Haritası (Roadmap)
1.  **Faz 1:** Akıllı sözleşmelerin yazılması ve Testnet üzerinde dağıtımı.
2.  **Faz 2:** Site sakini ve yönetici arayüzlerinin (Dashboard) tasarlanması.
3.  **Faz 3:** Pilot bölge seçimi ve ilk "Kripto-Aidat" testinin yapılması.
