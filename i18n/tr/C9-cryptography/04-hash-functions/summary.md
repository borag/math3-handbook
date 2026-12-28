---
title: Özet
source: content/C9-cryptography/04-hash-functions/summary.md
source_hash: "44046041"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Mesaj doğrulama kodu, gizli bir anahtarla bir etiket verir (@def:hmsg-mac). Etiket soran hiçbir verimli saldırgan yeni bir mesajın geçerli bir etiketini bulamıyorsa kod taklit edilemezdir; güçlü biçim, eski bir mesajın yeni bir etiketini de sayar (@def:hmsg-unforgeable). Eski etiketiyle yeniden gönderilen bir mesaj taklit değildir (@pit:hmsg-replay).
- Sözde rastgele bir fonksiyon, tek blokluk mesajlar için bir koddur; $\ell$ bitlik etiketler için kaybı $2^{-\ell}$'dir (@thm:hmsg-prf-mac). CBC-MAC'in zinciri farklı uzunluktaki mesajlar için başarısız olur (@prop:hmsg-cbc-mac-fails, @ex:hmsg-cbc-forgery).
- Polinom kodu, mesajı uzunluk bloğu olan bir polinom olarak okur ve bu polinomun gizli bir noktadaki değerini alır. Tek bir mesaj için her saldırgan, süresi ne olursa olsun, en çok $l/\lvert F \rvert$ olasılıkla taklit eder (@thm:hmsg-carter-wegman). Aynı maskeli iki etiket noktayı verir (@prop:hmsg-nonce-reuse).
- Hiçbir verimli saldırgan aynı değeri alan iki girdi bulamıyorsa bir özet fonksiyonu çakışmaya dirençlidir (@def:hmsg-collision-resistant). Doğum günü saldırısı $\ell$ bitlik bir çakışmayı yaklaşık $1.25 \cdot 2^{\ell/2}$ hesaplamadan sonra bulur (@prop:hmsg-birthday-attack); rho yöntemi bunun için neredeyse hiç bellek gerektirmez (@alg:hmsg-rho-collision).
- Merkle-Damgård yapısı, bir sıkıştırma fonksiyonuyla herhangi uzunluktaki metinlerin özetini alır ve çakışma direncini korur (@thm:hmsg-merkle-damgard). SHA-256 bu yolla kurulmuştur (@alg:hmsg-sha256). Zinciri çıktıdan devam edebilir, bu yüzden $H(k \,\|\, m)$ bir kod değildir (@prop:hmsg-length-extension, @pit:hmsg-secret-prefix).
- HMAC, bir anahtardan türetilen iki anahtarla iki kez özet alır (@def:hmsg-hmac). Sıkıştırma fonksiyonu iyi bir kodsa ve anahtarlı zincir çakışmaya zayıf olarak dirençliyse taklit edilemezdir (@prop:hmsg-hmac). SHA-3'ün süngeri durumun kapasite kısmını gizli tutar, bu yüzden onda uzunluk uzatma yoktur (@def:hmsg-sponge).
- Bir Merkle ağacı $2^D$ kaydı tek bir kökle taahhüt eder ve bir kaydın ispatında $D$ değer vardır (@def:hmsg-merkle-tree, @alg:hmsg-merkle-tree). Bir indiste farklı veriler için kabul edilen iki ispat bir çakışma verir (@thm:hmsg-merkle-tree).
- Rastgele kâhin modelinde özet fonksiyonu, bütün tarafların sorguladığı rastgele bir fonksiyondur (@def:hmsg-random-oracle). Bir ispat bilinmeyen değerleri kullanabilir, sorguları gözlemleyebilir ve cevapları programlayabilir. Anahtarlı bir rastgele kâhin, sözde rastgele bir fonksiyondur (@ex:hmsg-ro-prf), ama önünde bir anahtar olan SHA-256 bir kod değildir; demek ki model sezgiseldir.
- Doğrulamalı şifrelemede seçilmiş açık metin güvenliği ve taklit edilemez şifreli metinler vardır (@def:hmsg-authenticated). Bağımsız anahtarlarla önce şifrele sonra etiketle yöntemi bunu verir, seçilmiş şifreli metin güvenliğini de verir (@thm:hmsg-encrypt-then-mac). GCM, $2^{128}$ elemanlı cisim üzerinde bir polinom koduyla birlikte sayaç kipidir (@alg:hmsg-gcm); ChaCha20-Poly1305 ise bir akış şifresini $2^{130} - 5$ asalı modülüne göre bir polinom koduyla birleştirir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathrm{Mac}_k(m)$ | $m$ mesajının $k$ anahtarı altındaki etiketi | @sec:hmsg-opening |
| $\mathrm{Vrfy}_k(m, t)$ | bir kodun doğrulaması: $t$, $m$'nin geçerli bir etiketiyse 1, değilse 0 | @sec:hmsg-opening |
| $\mathrm{Adv}^{\mathrm{prf}}_F(\mathcal{D})$ | $\mathcal{D}$ ayırt edicisinin anahtarlı $F$ fonksiyonuna karşı avantajı | @sec:hmsg-opening |
| $P_m(x)$ | $m$'nin uzunluk bloğuyla birlikte mesaj polinomu | @sec:hmsg-carter-wegman |
| $(k, r)$ | polinom kodunun noktası ve maskesi | @sec:hmsg-carter-wegman |
| $H^s$ | herkese açık $s$ anahtarıyla özet fonksiyonu | @sec:hmsg-collisions |
| $h^s$ | herkese açık $s$ anahtarıyla bir sıkıştırma fonksiyonu | @sec:hmsg-merkle-damgard |
| $\mathrm{IV}$ | sabit ilk zincir değeri | @sec:hmsg-merkle-damgard |
| $z_i$ | $i$ adımdan sonraki zincir değeri | @sec:hmsg-merkle-damgard |
| $\mathrm{pad}(L)$ | yapının $L$ bitlik bir girdinin sonuna eklediği bitler | @sec:hmsg-merkle-damgard |
| $\mathrm{ipad}$ | HMAC'te, bir blok olacak kadar yinelenen 36 baytı | @sec:hmsg-hmac-sponge |
| $\mathrm{opad}$ | HMAC'te, bir blok olacak kadar yinelenen 5c baytı | @sec:hmsg-hmac-sponge |
| $r$ | bir süngerin oranı | @sec:hmsg-hmac-sponge |
| $c$ | bir süngerin kapasitesi | @sec:hmsg-hmac-sponge |
| $v_{j,k}$ | bir Merkle ağacının $j$ düzeyindeki $k$ düğümünün değeri | @sec:hmsg-merkle-tree |
| $\pi_j$ | bir yaprağın ispatında $j$ düzeyindeki değer | @sec:hmsg-merkle-tree |
| $J_0$ | GCM'nin nonce'tan yapılan ilk sayaç bloğu | @sec:hmsg-authenticated |
| $H$ | GCM kodunun $E_K(0^{128})$ noktası | @sec:hmsg-authenticated |
