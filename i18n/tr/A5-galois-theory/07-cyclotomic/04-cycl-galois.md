---
title: Galois grubu
source: content/A5-galois-theory/07-cyclotomic/04-cycl-galois.md
source_hash: "3574069a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}(\zeta_n)$ cisminin bir otomorfizması, $\zeta_n$'deki değeriyle belirlenir ve bu değer ilkel bir $n$. dereceden kök olmalıdır. İndirgenemezlik, her ilkel kökün ortaya çıktığını söyler. Böylece grup, üslerden okunabilir. @ex:ftgt-zeta7 bunu $n = 7$ için yaptı, bu kısım ise her $n$ için yapar.

## Tersinir elemanlar grubu

::: theorem thm:cycl-galois-group (Siklotomik bir cismin Galois grubu)
$n \geq 1$ olsun ve $\zeta = \zeta_n$ alalım. $\gcd(a, n) = 1$ olan her $a$ için, $\sigma_a(\zeta) = \zeta^a$ koşulunu sağlayan tek bir $\sigma_a \in \operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ vardır. $a \bmod n \mapsto \sigma_a$ dönüşümü bir izomorfizmadır:
$$ (\mathbb{Z}/n\mathbb{Z})^\times \to \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) . $$
Özel olarak bu grup değişmelidir ve mertebesi $\varphi(n)$'dir.
:::

::: proof
$G = \operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ olsun. Genişleme Galois olduğundan, @thm:ftgt-galois-equiv ve @thm:cycl-irreducible gereğince $\lvert G\rvert = [\mathbb{Q}(\zeta) : \mathbb{Q}] = \varphi(n)$ olur.

$\sigma \in G$ alalım. O zaman $\sigma(\zeta)$, $\zeta$'nın minimal polinomu olan $\Phi_n$'nin bir köküdür. Dolayısıyla $\gcd(a, n) = 1$ olacak biçimde $\sigma(\zeta) = \zeta^a$ yazılır. $\zeta$'nın mertebesi $n$ olduğundan, $a \bmod n$ sınıfı $\sigma$ tarafından belirlenir. Bu sınıfa $\omega(\sigma)$ deyin. Böylece $\omega : G \to (\mathbb{Z}/n\mathbb{Z})^\times$ dönüşümünü elde ederiz.

Bu dönüşüm bir homomorfizmadır. $\sigma(\zeta) = \zeta^a$ ve $\tau(\zeta) = \zeta^b$ ise $\sigma\tau(\zeta) = \sigma(\zeta^b) = \sigma(\zeta)^b = \zeta^{ab}$ olur. Dönüşüm birebirdir, çünkü $\sigma$, $\sigma(\zeta)$ ile belirlenir. İki grubun da $\varphi(n)$ elemanı vardır, bu yüzden $\omega$ bir izomorfizmadır. Tersi $a$'yı $\sigma_a$'ya gönderir.
:::

::: lean thm:cycl-galois-group
:::

$(\mathbb{Z}/n\mathbb{Z})^\times$ grubu, A3'teki $U(n)$ grubudur. Yapısı A3'ten bilinir (@prop:fab-units-structure, @cor:fab-units-cyclic). Tek sayı olan bir $p$ asalı için $n$ sayısı $1, 2, 4, p^k$ ya da $2p^k$ ise grup devirlidir. Diğer $n$ değerleri için grup, devirli grupların bir çarpımıdır. Karmaşık eşlenik alma, $\sigma_{-1}$ otomorfizmasıdır, çünkü $\bar\zeta = \zeta^{-1}$.

Değişmeli bir grubun her alt grubu normaldir. Bu yüzden @thm:ftgt-fundamental gereğince, $\mathbb{Q}(\zeta_n)$'nin her alt cismi $\mathbb{Q}$ üzerinde Galois'dır ve grubu $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunun bir bölüm grubudur.

## Yedinci dereceden birim kökler

$\zeta = \zeta_7$ olsun. $(\mathbb{Z}/7\mathbb{Z})^\times$ grubu, 3 tarafından üretilen, mertebesi 6 olan bir devirli gruptur. 6'nın her böleni için tek bir alt grubu vardır: aşikâr grup, mertebesi 2 olan $\{1, 6\}$, mertebesi 3 olan $\{1, 2, 4\}$ ve grubun tamamı.

$\{1, 6\}$ alt grubu, karmaşık eşlenik alma olan $\{1, \sigma_{-1}\}$ grubudur. Sabit cismi $\zeta + \zeta^{-1} = 2\cos(2\pi/7)$ sayısını içerir ve bu sayının derecesi @prop:rcc-heptagon gereğince 3'tür. $\{1, 6\}$ alt grubunun indeksi de 3'tür, bu yüzden sabit cisim $\mathbb{Q}(\cos(2\pi/7))$'dir.

$\{1, 2, 4\}$ alt grubu $\eta = \zeta + \zeta^2 + \zeta^4$ sayısını sabit bırakır ve $\eta' = \zeta^3 + \zeta^5 + \zeta^6$ sayısını kendisine gönderir. @ex:ftgt-period örneğindeki gibi $\eta + \eta' = -1$ ve $\eta\eta' = 2$ olur. Böylece $\eta$, kökleri $(-1 \pm \sqrt{-7})/2$ olan $x^2 + x + 2$ polinomunun bir köküdür. Sabit cisim $\mathbb{Q}(\sqrt{-7})$'dir. @fig:cycl-zeta7-lattices içindeki resim her iki kafesi de gösterir.

::: figure fig:cycl-zeta7-lattices {fig=a5-cycl-zeta7-lattices width=0.95}
$\mathbb{Q}(\zeta_7)$ için temel teorem. Solda: mertebesi 6 olan devirli grup $(\mathbb{Z}/7\mathbb{Z})^\times$'in alt grupları, ayrıtlarda indekslerle. Sağda: alt cisimler, ayrıtlarda derecelerle. Her alt grup, kendi sabit cisminin bulunduğu yerde durur ve sıralama ters çevrilmiştir.
:::

## Sekizinci dereceden birim kökler

$n = 8$ için $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$ grubu devirli değildir: 1'den başka her elemanın mertebesi 2'dir. Bu grup Klein dörtlü grubu $V_4$'tür. $\zeta = \zeta_8 = (1 + i)/\sqrt 2$ için mertebesi 2 olan her alt grup bir toplamı sabit bırakır:

- $\sigma_7$, $\zeta + \zeta^7 = \sqrt 2$ sayısını sabit bırakır;
- $\sigma_5$, $\zeta^2 = i$ sayısını sabit bırakır, çünkü $\zeta^{10} = \zeta^2$;
- $\sigma_3$, $\zeta + \zeta^3 = i\sqrt 2 = \sqrt{-2}$ sayısını sabit bırakır.

Böylece $\mathbb{Q}(\zeta_8)$ cisminin $\mathbb{Q}(\sqrt 2)$, $\mathbb{Q}(i)$ ve $\mathbb{Q}(\sqrt{-2})$ olmak üzere üç kuadratik alt cismi vardır (@fig:cycl-zeta8-lattices). Bu resim, @prop:ftgt-v4 önermesindeki $\mathbb{Q}(\sqrt 2, \sqrt 3)$ resmiyle aynıdır, yalnızca başka karekökler vardır.

::: figure fig:cycl-zeta8-lattices {fig=a5-cycl-zeta8-lattices width=0.95}
$\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$ için temel teorem. Solda: Klein dörtlü grubu olan $(\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$ grubunun alt grupları. Sağda: sabit cisimler. Her ayrıtın indeksi solda 2, derecesi sağda 2'dir.
:::

## Bileşik cisimler ve kesişimler

Farklı düzeylerdeki siklotomik cisimler, ebob ve ekok ile birbirine oturur.

::: proposition prop:cycl-compositum (Siklotomik cisimlerin bileşikleri ve kesişimleri) {lean="none: the proof is long and is left to a later pass"}
$m, n \geq 1$, $d = \gcd(m, n)$ ve $l = \operatorname{lcm}(m, n)$ olsun. O zaman $\mathbb{Q}(\zeta_m)\mathbb{Q}(\zeta_n) = \mathbb{Q}(\zeta_l)$ ve $\mathbb{Q}(\zeta_m) \cap \mathbb{Q}(\zeta_n) = \mathbb{Q}(\zeta_d)$ olur.
:::

::: proof
$\zeta_m = \zeta_l^{l/m}$ ve $\zeta_n = \zeta_l^{l/n}$ olduğundan bileşik cisim $\mathbb{Q}(\zeta_l)$ içinde kalır. $l/m$ ve $l/n$ sayıları aralarında asaldır, bu yüzden bazı $u, v$ tam sayıları için $u(l/m) + v(l/n) = 1$ olur. O zaman $\zeta_l = \zeta_m^u\zeta_n^v$ bileşik cismin içindedir.

Kesişim için $L = \mathbb{Q}(\zeta_m)$ ve $F = \mathbb{Q}(\zeta_n)$ yazalım. @prop:ftgt-compositum gereğince $[LF : F] = [L : L \cap F]$ olur. Böylece
$$ [L \cap F : \mathbb{Q}] = \frac{[L : \mathbb{Q}][F : \mathbb{Q}]}{[LF : \mathbb{Q}]} = \frac{\varphi(m)\varphi(n)}{\varphi(l)} = \varphi(d) . $$
Son adımda $\varphi(k) = k\prod_{p \mid k}(1 - 1/p)$ ve $mn = ld$ kullanılır. Bir asal sayı, ancak ve ancak $m$'yi ya da $n$'yi bölüyorsa $l$'yi böler; ancak ve ancak ikisini birden bölüyorsa $d$'yi böler. Şimdi $\mathbb{Q}(\zeta_d)$, $L \cap F$ içinde yer alır ve derecesi $\varphi(d)$'dir, bu yüzden kesişimin kendisidir.
:::

$m = 3$ ve $n = 5$ için önerme, @ex:cycl-phi15 örneğindeki gibi $\mathbb{Q}(\zeta_3) \cap \mathbb{Q}(\zeta_5) = \mathbb{Q}$ verir. Aralarında asal $m$ ve $n$ için @prop:ftgt-compositum önermesinin 2. maddesi, A3'teki izomorfizma olan $(\mathbb{Z}/mn\mathbb{Z})^\times \cong (\mathbb{Z}/m\mathbb{Z})^\times \times (\mathbb{Z}/n\mathbb{Z})^\times$ sonucunu verir (@cor:sdp-units-crt).

::: check chk:cycl-galois
1. $\mathbb{Q}(\zeta_{12})$ üzerinde karmaşık eşlenik alma, $(\mathbb{Z}/12\mathbb{Z})^\times$ grubunun hangi elemanıdır? Grup devirli midir?
2. $\mathbb{Q}(\zeta_{12})$ içinde $\{1, 11\}$ alt grubunun sabit cismini bulun.
3. $\mathbb{Q}(\zeta_{12}) \cap \mathbb{Q}(\zeta_{18})$ nedir?
:::
