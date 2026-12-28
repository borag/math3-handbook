---
title: Alıştırmalar
source: content/C9-cryptography/06-discrete-logarithms/exercises.md
source_hash: "884ffe28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:dlgc-exchange {level=1}
$572^{456} \bmod 2039$ ve $1777^{123} \bmod 2039$ değerlerini ardışık kare almayla hesaplayın ve ikisinin de @ex:dlgc-exchange içindeki ortak 348 değerini verdiğini kontrol edin. Her kuvvet 2039 modülünde kaç çarpma gerektirir?
:::

::: exercise exr:dlgc-decrypt {level=1}
@ex:dlgc-elgamal içindeki alıcının gizli anahtarı $x = 123$'tür. $(1777, 930)$ şifreli metnini adım adım çözün: $1777^{123} \bmod 2039$'u, bunun 2039 modülündeki tersini ve mesajı bulun.
:::

::: exercise exr:dlgc-parity {level=1}
$p = 2039$ ve bir ilkel kök olan $r = 7$ alın. Yalnızca Euler ölçütünü kullanarak $2$'nin, $5$'in ve $11$'in 7 tabanına göre indekslerinin paritesini bulun. İlk iki cevabı, @ex:dlgc-index-calculus içindeki $L_2 = 1344$ ve $L_5 = 664$ logaritmalarıyla karşılaştırın.
:::

::: exercise exr:dlgc-order {level=2}
@prop:dlgc-order önermesini ispatlayın. 1. maddede $(g^b)^a$ kuvvetinin grup işlemlerini ardışık kare almayla sayın. 2. maddede ayırt edicinin gerçek dünyada tam $\varepsilon$ olasılıkla, rastgele dünyada tam $1/q$ olasılıkla 1 döndürdüğünü gösterin.
:::

::: exercise exr:dlgc-randomize {level=2}
@lem:dlgc-randomize lemmasını ispatlayın. Üçlünün $(x, y, z)$ üslerini sabit tutun. $d = 0$ için her Diffie-Hellman üçlüsünün, $(u, v, w)$'nin tam olarak $q$ seçiminden geldiğini gösterin. $d \ne 0$ için @eq:dlgc-randomize içindeki $(u, v, w) \mapsto (x', y', z')$ dönüşümünün $(\mathbb{Z}/q\mathbb{Z})^3$'ün birebir örten bir dönüşümü olduğunu gösterin. İspat, $q$'nun asal olduğunu nerede kullanır?
:::

::: exercise exr:dlgc-double {level=2}
Gizli anahtar olmadan, @ex:dlgc-elgamal içindeki $(1777, 930)$ şifreli metnini, $m$ bilinmeyen mesaj olmak üzere, $2m$'nin bir şifreli metnine dönüştürün ve $x = 123$ ile çözümünün $1060$ olduğunu kontrol edin. Sonra herkesin, $m$'nin bir ElGamal şifreli metnini, dağılımı $m$'nin yeni bir şifrelemesinin dağılımı olan bir $m$ şifreli metnine nasıl dönüştürebileceğini gösterin.
:::

::: exercise exr:dlgc-elgamal-bit {level=2}
ElGamal'ı $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun tamamında, bir $g$ ilkel kökü ve $1, \ldots, p - 1$ mesajlarıyla çalıştırın. $m$'nin Legendre sembolünün $pk$ ve şifreli metinden $O(\log p)$ çarpmayla hesaplanabildiğini gösterin. Sonra seçilmiş açık metinli oyunda avantajı $\frac12$ olan bir saldırgan verin.
:::

::: exercise exr:dlgc-pohlig-hellman {level=2}
$5$ sayısı $2017$ asalı modülünde bir ilkel köktür ve $2016 = 2^5 \cdot 3^2 \cdot 7$'dir. $5^x \equiv 1000 \pmod{2017}$ olan $x$'i bulmak için @prop:eccr-pohlig-hellman önermesini kullanın: $x$'i $32$ modülünde bit bit, $9$ modülünde basamak basamak ve $7$ modülünde bulun ve bunları birleştirin. Mertebesi bu olan bir grup, değişim için neden kötü bir seçimdir?
:::

::: exercise exr:dlgc-index-target {level=2}
@ex:dlgc-index-calculus içindeki $L_2 = 1344$, $L_3 = 1278$, $L_5 = 664$ ve $L_7 = 1$ logaritmalarını kullanarak $1777$'nin 2039 modülünde 7 tabanına göre indeksini bulun. Sonra örneğin sonundaki gibi $4^y \equiv 1777$ olan $y$'yi bulun. Program, $1777 \cdot 7^s$'nin ilk pürüzsüz değerini $s = 36$'da bulur.
:::

::: exercise exr:dlgc-safe-prime {level=2}
$p = 2q + 1$ olsun; burada $q > 2$ ve $p$ asaldır. $\mathbb{G}$, $p$ modülündeki kareler grubu olsun.

1. $\mathbb{G}$'nin, $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunun $q$ mertebeli tek alt grubu olduğunu ve ancak ve ancak $y^q \equiv 1 \pmod p$ ise $y \in \mathbb{G}$ olduğunu gösterin.
2. $-1$'in $p$ modülünde bir kare olmadığını gösterin. Buradan, her $m \in \{1, \ldots, q\}$ için $m$ ve $p - m$'den tam olarak birinin $\mathbb{G}$ içinde olduğu, dolayısıyla bunun $1, \ldots, q$ tam sayılarını $\mathbb{G}$'nin elemanları olarak kodlamanın ve geri dönmenin bir yolunu verdiği sonucunu çıkarın.
3. Örnek grupta $3$ ve $7$'yi kodlayın.
:::

::: exercise exr:dlgc-squares {level=3}
$\mathbb{G}$, üreteci $g$ olan, asal $q$ mertebeli devirli bir grup olsun ve $q$ tek sayı olsun. Kare problemi, $g^a$ verildiğinde $g^{a^2}$'yi ister.

1. Kare problemini her zaman çözen bir algoritmanın, hesaplamalı problem için üç çağrı yapan bir algoritma verdiğini gösterin.
2. Kareler için algoritma, düzgün dağılımlı bir $g^a$ üzerinde $\varepsilon$ olasılıkla başarılı olsun. Her çağrıyı rastgeleleştirin ve hesaplamalı problemin her girdide en az $3\varepsilon - 2$ olasılıkla çözüldüğünü gösterin.
3. Tersine, hesaplamalı problem için avantajı $\varepsilon$ olan bir algoritmanın, kare problemi için her girdide $\varepsilon$ olasılıkla başarılı olan bir algoritma verdiğini gösterin.
:::

::: exercise exr:dlgc-hashed-elgamal {level=3}
@prop:dlgc-hashed-elgamal önermesini ispatlayın. $G_0$ ve $G_1$ oyunlarını açıkça yazın ve $E$ olayına kadar aynı olduklarını gösterin. Sonra $\mathcal{B}$'nin, $\mathcal{A}$'nın meydan okumadan sonra yaptığı sorgular dâhil, $\mathcal{A}$'nın kâhin sorgularını doğru dağılımla cevapladığını gösterin.
:::

::: exercise exr:dlgc-generic-cdh {level=3}
Genel grup modelinde, hesaplamalı problem için genel bir algoritma, bağımsız ve düzgün dağılımlı $x, y$ için $\sigma(1)$, $\sigma(x)$ ve $\sigma(y)$ alır ve $\sigma(xy)$ dizgisini döndürürse kazanır. En çok $m$ kâhin çağrısıyla en çok şu olasılıkla kazandığını gösterin:
$$ \frac{(m + 3)(m + 2)}{2q} + \frac{2}{q} + \frac{1}{q - m - 3} . $$
@thm:dlgc-generic-bound teoreminin ispatını $a + bX + cY$ polinomlarıyla kullanın; ayrıca $\mathbb{Z}/q\mathbb{Z}$ üzerinde iki değişkenli, toplam derecesi $k$ olan sıfırdan farklı bir polinomun düzgün dağılımlı bir noktada en çok $k/q$ olasılıkla sıfır olduğu olgusunu kullanın.
:::

::: exercise exr:dlgc-light-fails {level=3}
Cramer ve Shoup'un hafif şemasının (@def:dlgc-cramer-shoup), @def:rsac-pke-security anlamında seçilmiş şifreli metinler altında güvenli olmadığını gösterin. Meydan okumadan sonra bir şifre çözme sorgusu yapan ve avantajı $\frac12$ olan bir saldırgan verin. Saldırgan özet fonksiyonunun bir çakışmasını bulmadıkça, aynı sorgu tam şemaya karşı neden başarısız olur?
:::

::: exercise exr:dlgc-cramer-shoup-full {level=4 source=cramershoup1998}
@prop:dlgc-cramer-shoup-full önermesini şu biçimde bir sınırla ispatlayın:
$$ \mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{B}_1) + \mathrm{Adv}_{\mathrm{CR}}(\mathcal{B}_2) + \frac{Q + 1}{q} . $$
@thm:dlgc-cramer-shoup teoreminin ispatındaki üç adımı izleyin. Meydan okumadan sonraki sorgular üç duruma ayrılır: meydan okumayla aynı $(u_1, u_2, e)$, özeti aynı olan farklı bir üçlü ve farklı bir özet.
:::

::: exercise exr:dlgc-relations {level=4 source=adleman1979}
$\Psi(x, B)$, $[1, x]$ içindeki $B$-pürüzsüz tam sayıların sayısı olsun. $u \to \infty$ ve $u < (\ln x)^{1/2}$ iken $\Psi(x, x^{1/u}) = x\, u^{-u(1 + o(1))}$ olduğunu, bir $r^k \bmod p$ kuvvetinin, $p$'den küçük düzgün dağılımlı bir tam sayının pürüzsüz olması olasılığıyla pürüzsüz olduğunu ve yaklaşık $\pi(B)$ bağıntının tam ranka ulaştığını varsayın. $p$'den küçük bir tam sayının $B$-pürüzsüz olup olmadığı testinin $L_p[1/2, o(1)]$ işleme mal olduğunu da varsayın. Son olarak, $n$ denklemli seyrek bir sistemin $n^{2 + o(1)}$ işlemle çözüldüğünü varsayın. $B = L_p[1/2, c]$ koyun. Bağıntıların maliyetinin $L_p[1/2, c + 1/(2c)]$, doğrusal cebirin maliyetinin $L_p[1/2, 2c]$ olduğunu ve $c = 1/\sqrt{2}$ seçiminin toplam $L_p[1/2, \sqrt{2}]$ verdiğini gösterin. Her test, $B$'ye kadar olan $\pi(B)$ asalla yalın deneme bölmesi olursa bağıntıların maliyeti ve toplam ne olur?
:::

::: exercise exr:dlgc-compute {level=2 compute=true}
`dlog` paketinin `Kangaroo` fonksiyonu @alg:dlgc-kangaroo algoritmasını çalıştırır. 2039 modülünde $\log_4 572$'yi $(k, N) = (5, 20)$, $(6, 32)$, $(7, 48)$ ve $(8, 64)$ ile bulun ve sıçramaları sayın. Her ayarı 1019 hedefin hepsinde çalıştırın ve başarısızlıkları sayın. Ayarlardan biri hedeflerin çoğunda başarısız olur. Bir ayarın başarısızlıklarının neden hedeften hedefe bağımsız olmadığını açıklayın.
:::

::: exercise exr:dlgc-lean {level=2 lean=true}
Bir grup elemanının üsleri yalnızca mertebesi modülünde önemlidir. Bunu, mertebesi örnek grubun mertebesi olan 1019 olan bir eleman için Lean'de ispatlayın. Mathlib'de `pow_eq_pow_iff_modEq` vardır; bu, `x ^ n = x ^ m ↔ n ≡ m [MOD orderOf x]` olduğunu söyler.

```lean
example {G : Type*} [Group G] (g : G) (a b : ℕ) (h : orderOf g = 1019) :
    g ^ a = g ^ b ↔ a % 1019 = b % 1019 := by
  sorry
```
:::
