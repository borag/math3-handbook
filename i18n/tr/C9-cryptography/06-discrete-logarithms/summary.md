---
title: Özet
source: content/C9-cryptography/06-discrete-logarithms/summary.md
source_hash: "d5a198ff"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Değişimde Alice $g^a$, Bob $g^b$ gönderir ve ikisi de $g^{ab}$'yi hesaplar. İki mesajın yerine de $g^e$ koyan bir saldırgan her tarafla bir anahtar paylaşır ve hiçbir taraf bunu göremez (@prop:dlgc-man-in-the-middle). Çare kimlik doğrulamadır.
- Üç problem, ayrık logaritma, hesaplamalı problem (@def:dlgc-cdh) ve karar problemidir (@def:dlgc-ddh). Her biri en az bir önceki kadar kolaydır (@prop:dlgc-order). $(\mathbb{Z}/p\mathbb{Z})^\times$ içinde Legendre sembolü karar problemini $\frac12$ avantajla çözer (@prop:dlgc-ddh-fails), bu yüzden bölüm asal mertebeli gruplarda çalışır.
- Rastgele bir dönüşüm, bir üçlünün $z - xy$ sapmasını düzgün dağılımlı bir $w$ ile çarpar (@lem:dlgc-randomize). Bu yüzden avantajı $\varepsilon$ olan bir ayırt edici, $O(\log(1/\delta)/\varepsilon^2)$ çağrıyla her üçlüye karar verir (@thm:dlgc-self-reduction).
- ElGamal şifrelemesi $(g^r, m h^r)$ gönderir (@def:dlgc-elgamal). Ancak ve ancak karar problemi zor ise CPA güvenlidir (@thm:dlgc-elgamal). Biçimlendirilebilirdir, bu yüzden seçilmiş şifreli metinler altında başarısız olur. Rastgele kâhinle özetli ElGamal yalnızca hesaplamalı problemi gerektirir (@prop:dlgc-hashed-elgamal).
- Cramer ve Shoup'un hafif şeması, yalnızca anahtar sahibinin yapabildiği bir test ekler. $\mathrm{Adv} \le \mathrm{Adv}_{\mathrm{DDH}} + (Q + 1)/q$ ile, meydan okumadan önceki sorgulara karşı güvenlidir (@thm:dlgc-cramer-shoup). Çakışmaya dirençli bir özet fonksiyonuyla tam şema CCA güvenlidir (@prop:dlgc-cramer-shoup-full).
- Rho yöntemi ve kangurular (@alg:dlgc-kangaroo) yaklaşık $\sqrt{q}$ işlem kullanır. $m$ işlemli genel bir algoritma en çok $((m + 2)^2/2 + 1)/q$ olasılıkla kazanır (@thm:dlgc-generic-bound).
- İndis hesabı, pürüzsüz kuvvetlerden küçük asalların logaritmalarını, sonra da herhangi bir logaritmayı bulur (@alg:dlgc-index-calculus). Maliyeti $p$ cinsinden alt üsteldir; bu yüzden $p$ binlerce bitlik olmalıdır, oysa $q$ ve eğri grupları için güvenlik düzeyinin yalnızca iki katı yeter. $p$ için tek bir ön hesap, bu $p$'yi kullanan bütün değişimlere yarar.
- Bir ayrık logaritma, $f(s, t) = g^s h^{-t}$'nin periyot kafesinde gizlidir ve bir dual ikili onu verir (@prop:dlgc-period-lattice). Shor'un kuantum algoritması böyle ikilileri polinom zamanda bulur (@thm:dlgc-shor).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(\mathbb{G}, q, g)$ | bir $\mathrm{Gen}$ grup üretme algoritmasından gelen, üreteci $g$ olan, asal $q$ mertebeli devirli bir grup | @sec:dlgc-assumptions |
| $\mathrm{Adv}_{\mathrm{CDH}}$, $\mathrm{Adv}_{\mathrm{DDH}}$ | hesaplamalı problem ve karar problemi için avantajlar | @sec:dlgc-assumptions |
| $\left(\frac{y}{p}\right)$ | $y$'nin $p$ modülündeki Legendre sembolü | @sec:dlgc-assumptions |
| $d = z - xy$ | $(g^x, g^y, g^z)$ üçlüsünün sapması | @sec:dlgc-self-reduction |
| $(c_1, c_2)$ | bir ElGamal şifreli metni | @sec:dlgc-elgamal |
| $(u_1, u_2, e, v)$ | Cramer ve Shoup'un bir şifreli metni | @sec:dlgc-cramer-shoup |
| $\sigma$ | genel grup modelinde $\mathbb{Z}/q\mathbb{Z}$'nin dizgilerle bir kodlaması | @sec:dlgc-generic |
| $L_p[\alpha, c]$ | indis hesabının maliyetinin alt üstel fonksiyonu | @sec:dlgc-index-calculus |
| $L$ | $\{(s, t) : s \equiv tx \pmod q\}$ periyot kafesi | @sec:dlgc-quantum |
