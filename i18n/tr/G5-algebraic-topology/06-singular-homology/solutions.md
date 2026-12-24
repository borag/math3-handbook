---
title: "Çözümler"
source: content/G5-algebraic-topology/06-singular-homology/solutions.md
source_hash: "5f358d07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:shom-examples
1. $12 - 30 + 20 = 2$; bu, küp ve dörtyüzlü için bulunan değerdir.
2. $1$ derecesindeki sınırlar $a + b - c$'nin katlarıdır. $a + b$ zinciri böyle bir kat değildir, dolayısıyla bir sınır değildir. $a + b - c$ zinciri $\partial \sigma$'dır, dolayısıyla bir sınırdır.
3. Rank $E - V + 1 = 14 - 10 + 1 = 5$'tir.
:::

::: answer chk:shom-chain-complex
1. $\partial_2$ birebirdir, dolayısıyla $H_2 = 0$'dır. $C_1$'in tamamı çevrimlerdir ve sınırlar $3 \mathbb{Z} \oplus 0$'dır, dolayısıyla $H_1 \cong \mathbb{Z}/3 \oplus \mathbb{Z}$'dir. $\partial_1 = 0$ olduğundan $H_0 = \mathbb{Z}$'dir.
2. Her $z$ çevrimi için $f_*[z] = [f(z)] = [0] = 0$ olur. Burada $f = f' = 0$'dır ve $s = 0$ için $\partial s + s \partial = 0 = f' - f$ olur.
3. $b_0 = 4 - 3 = 1$, $b_1 = 6 - 3 - 3 = 0$ ve $b_2 = 4 - 3 = 1$'dir ve burulma yoktur. Demek ki $H_0 \cong \mathbb{Z}$, $H_1 = 0$ ve $H_2 \cong \mathbb{Z}$'dir. Bunlar, @ex:shom-tetrahedron örneğindeki gibi, bir dörtyüzlünün sınırının sayılarıdır.
:::

::: answer chk:shom-simplicial
1. $\partial [v_0, v_1, v_2, v_3] = [v_1, v_2, v_3] - [v_0, v_2, v_3] + [v_0, v_1, v_3] - [v_0, v_1, v_2]$'dir. Bu toplamın sınırının on iki terimi vardır. $[v_i, v_j]$ ayrıtı, onu içeren iki üçgende, her işaretle bir kez geçer. Örneğin $[v_2, v_3]$, $\partial [v_1, v_2, v_3]$'te $+$ ile, $-\partial [v_0, v_2, v_3]$'te $-$ ile geçer. Demek ki toplam $0$'dır.
2. Aynı üç yüzü olan, sınırları boyunca yapıştırılmış iki $[v_0, v_1, v_2]$ üçgeni alın. Bunun için $3$ köşe ve $3$ ayrıt gerekir. İki üçgenli hiçbir yapıya daha azı yetmez: her ayrıt üçgenlerin iki kenarında bulunur, dolayısıyla $2E = 3F = 6$'dır ve o zaman $\chi(S^2) = 2$, $V = 3$ verir.
3. Sınırlar $m \, \partial \sigma + n \, \partial \tau = (n - m)(a - b) + (m + n) c$'dir. $c$ için $n = m$ ve $m + n = 1$ gerekir; bunun tam sayı çözümü yoktur. $2 c$ için $m = n = 1$ alın: $\partial (\sigma + \tau) = 2c$.
:::

::: answer chk:shom-singular
1. Her $\sigma \circ \delta_i$ yüzü $x$'teki $c_x$ sabit $1$-simpleksidir, dolayısıyla $\partial \sigma = c_x - c_x + c_x = c_x$ olur.
2. Yol bileşenleri $[1, 2]$, $\{ 0 \}$ ve $n \ge 2$ için her $1/n$ noktasıdır. Uzaydaki bir yol $1/n$ biçimindeki bir noktadan ayrılamaz, çünkü bu noktalar yalıtılmıştır. $0$'dan başlayan bir yol sabittir: görüntüsü bağlantılıdır ve $0$'ı içerir ve $0$ ile başka bir noktayı içeren her bağlantılı küme bütün bir aralığı içerirdi. Demek ki $H_0$, @thm:shom-h0 gereğince rankı $\aleph_0$ olan serbest Abel grubudur.
3. $H_0(X) \cong \mathbb{Z}^2$'dir, dolayısıyla $\tilde{H}_0(X) \cong \mathbb{Z}$'dir.
:::

::: answer chk:shom-invariance
1. $x$ noktası, değeri $x$ olan $\Delta^0 \to X$ tekil $0$-simpleksidir. O zaman $P x$, $f(x)$'ten $g(x)$'e giden $t \mapsto F(x, t)$ yoludur ve $\partial P x = g(x) - f(x)$'tir.
2. $G = F \circ (\sigma \times \mathrm{id})$ ile @eq:shom-prism eşitliği $P \sigma = G \circ [v_0, w_0, w_1] - G \circ [v_0, v_1, w_1]$ verir. İki üçgen, $\Delta^1 \times I$ karesini $v_0$'dan $w_1$'e giden köşegen boyunca böler.
3. Çember üzerindeki koni büzülebilirdir, dolayısıyla homolojisi bir noktanınkidir: $H_0 \cong \mathbb{Z}$ ve $n \ge 1$ için $H_n = 0$.
:::

::: answer chk:shom-hurewicz
1. Madde 3, $(f \cdot g) \cdot k \sim (f \cdot g) + k$ ve $f \cdot g \sim f + g$ verir, dolayısıyla $(f \cdot g) \cdot k \sim f + g + k$ olur.
2. $h(a b a^{-1} b^{-1}) = [a] + [b] - [a] - [b] = 0$ ve $h(a^2 b^{-1}) = 2 [a] - [b]$'dir.
3. $7$ ile aralarında asal herhangi bir $r$ için $L(7, r)$ mercek uzayı.
:::

::: answer chk:shom-comparison
1. @eq:shom-euler gereğince Euler karakteristiği $V - E = b_0 - b_1$'dir ve @thm:shom-h0 gereğince $b_0 = k$'dir. Demek ki $b_1 = E - V + k$ ve $n \ge 2$ için $b_n = 0$'dır.
2. Kompleksin tek bir köşesi vardır, dolayısıyla bağlantılıdır ve $b_0 = 1$'dir. O zaman $1 - 3 + 2 = 0 = 1 - 1 + b_2$ olur, dolayısıyla $b_2 = 0$'dır.
3. Tablo $(b_0, b_1, b_2)$ için $S^2$'de $(1, 0, 1)$, $T^2$'de $(1, 2, 1)$, $\mathbb{R}P^2$'de $\mathbb{Z}/2$ burulmasıyla $(1, 0, 0)$ ve $K$'de $\mathbb{Z}/2$ burulmasıyla $(1, 1, 0)$ verir. Bunların hiçbir ikisi aynı değildir.
:::

## Alıştırmalar

::: solution exr:shom-dd-triangle
1. $\partial [0, 1, 2] = [1, 2] - [0, 2] + [0, 1]$'dir. O zaman $\partial \partial [0, 1, 2] = (2 - 1) - (2 - 0) + (1 - 0)$ olur. $0$ köşesi $+0$ ve $-0$ olarak, $1$ köşesi $-1$ ve $+1$ olarak, $2$ köşesi $+2$ ve $-2$ olarak geçer. Demek ki toplam $0$'dır.
2. $D_1$, @ex:shom-triangle örneğindeki matristir ve $D_2$, $[0, 1]$, $[0, 2]$, $[1, 2]$ tabanında $(1, -1, 1)$ sütunudur. $D_1$'in üç satırı $-1 + 1 + 0 = 0$, $1 + 0 - 1 = 0$ ve $0 - 1 + 1 = 0$ verir, dolayısıyla $D_1 D_2 = 0$'dır.
3. $c = (3, 3, 1)$, $r_1 = 2$ ve $r_2 = 1$'dir ve bütün değişmez çarpanlar $1$'dir. Demek ki $b_0 = 3 - 2 = 1$, $b_1 = 3 - 2 - 1 = 0$ ve $b_2 = 1 - 1 = 0$'dır. Homoloji $\mathbb{Z}$, $0$, $0$'dır. Uzay bir üçgendir; bu üçgen dışbükeydir, dolayısıyla büzülebilirdir. @thm:shom-simplicial-singular ve @cor:shom-contractible gereğince homolojisi bir noktanınkidir.
:::

::: solution exr:shom-three-points
1. $\Delta^n$ yol bağlantılıdır, dolayısıyla $X$'e giden bir dönüşüm altındaki görüntüsü tek bir noktadır. Demek ki tam üç tekil $n$-simpleks vardır: değerleri $p$, $q$ ve $r$ olan sabit dönüşümler. Sabit bir simpleksin her yüzü aynı değerle sabittir. Demek ki zincir kompleksleri olarak $C(X) = C(\{ p \}) \oplus C(\{ q \}) \oplus C(\{ r \})$'dir.
2. @thm:shom-point ve madde 1 gereğince $H_0(X) \cong \mathbb{Z}^3$ ve $n \ge 1$ için $H_n(X) = 0$'dır. O zaman $\tilde{H}_0(X) \cong \mathbb{Z}^2$ ve $n \ge 1$ için $\tilde{H}_n(X) = 0$'dır.
3. $\mathbb{Q}$'daki bir yolun görüntüsü bağlantılıdır. $\mathbb{Q}$'nun, $x < y$ gibi iki noktası olan bağlantılı bir alt kümesi, aralarındaki bir irrasyonel sayıyı içerirdi. Demek ki her yol sabittir ve yol bileşenleri noktalardır. @thm:shom-h0 gereğince $H_0(\mathbb{Q})$, sayılabilir $\mathbb{Q}$ kümesi üzerindeki serbest Abel grubudur.
:::

::: solution exr:shom-triangle-boundary
1. $c = (3, 3)$'tür ve $D_1$, @ex:shom-triangle örneğindeki matristir; $r_1 = 2$ ve değişmez çarpanlar $1$, $1$'dir. Demek ki $H_0 \cong \mathbb{Z}$ ve $H_1 \cong \mathbb{Z}^{3 - 2} = \mathbb{Z}$'dir; $H_1$'i $[0, 1] + [1, 2] - [0, 2]$ üretir.
2. $\partial e = v - v = 0$ olan bir $v$ köşesi ve bir $e$ ayrıtı vardır. Demek ki $H_0 = \mathbb{Z} v$ ve $H_1 = \mathbb{Z} e$'dir.
3. İki $e$ ve $f$ ayrıtı için $\partial e = \partial f = w - u$'dur. O zaman $r_1 = 1$'dir, dolayısıyla $H_0 \cong \mathbb{Z}$'dir ve çevrimler $e - f$'nin katlarıdır. Demek ki $H_1 = \mathbb{Z} (e - f)$'dir. Üç durumda da sonuç, @thm:shom-simplicial-singular teoreminin öngördüğü gibi, $H_0 \cong H_1 \cong \mathbb{Z}$'dir.
:::

::: solution exr:shom-euler-count
Yirmiyüzlü $12 - 30 + 20 = 2$ verir. $b_0 = b_2 = 1$ ve $b_1 = 0$ olan $S^2$'nin bir üçgenlemesidir, dolayısıyla @eq:shom-euler eşitliği $1 - 0 + 1 = 2$ verir.

Silindir için $0$, $1$, $2$ köşelerini alt çembere, $3$, $4$, $5$ köşelerini üst çembere koyun. $\{0, 1, 3\}$, $\{1, 3, 4\}$, $\{1, 2, 4\}$, $\{2, 4, 5\}$, $\{0, 2, 5\}$ ve $\{0, 3, 5\}$ üçgenlerini alın. Ayrıtlar, iki çemberin $6$ ayrıtı ve $6$ eğik ayrıttır, dolayısıyla $E = 12$'dir. O zaman $V - E + F = 6 - 12 + 6 = 0$ olur. Silindir, $b_0 = b_1 = 1$ olan $S^1$'e homotopi denktir ve $1 - 1 = 0$'dır.
:::

::: solution exr:shom-lean-triangle
Çarpım, $3 \times 1$ boyutunda bir tam sayı matrisidir, dolayısıyla her eleman hesaplanabilir. `decide` taktiği üç elemanı hesaplar ve her birinin $0$ olduğunu kontrol eder.

```lean
import Mathlib.LinearAlgebra.Matrix.Notation

def d1 : Matrix (Fin 3) (Fin 3) ℤ := !![-1, -1, 0; 1, 0, -1; 0, 1, 1]

def d2 : Matrix (Fin 3) (Fin 1) ℤ := !![1; -1; 1]

example : d1 * d2 = 0 := by
  decide
```

`decide` kullanmayan bir ispat elemanları teker teker ele alır: `ext i j; fin_cases i <;> fin_cases j <;> rfl`.
:::

::: solution exr:shom-wedge
1. $\partial a = \partial b = v - v = 0$'dır, dolayısıyla $H_0 = \mathbb{Z} v$ ve $H_1 = \mathbb{Z} a \oplus \mathbb{Z} b \cong \mathbb{Z}^2$'dir. Daha yüksek derecelerdeki bütün gruplar $0$'dır.
2. Bir simpleksel komplekste bir çember için en az $3$ köşe gerekir. $0$ köşesini paylaşan $\{0, 1, 2\}$ ve $\{0, 3, 4\}$ gibi iki üçgen sınırı alın. O zaman $c = (5, 6)$'dır ve çizge bağlantılıdır, dolayısıyla $r_1 = 4$'tür. Demek ki $H_0 \cong \mathbb{Z}$ ve $H_1 \cong \mathbb{Z}^{6 - 4} = \mathbb{Z}^2$'dir.
3. $\pi_1$, @prop:svk-wedge gereğince $a$ ve $b$ üzerinde serbesttir ve değişmelileştirmesi, bulunduğu gibi, $\mathbb{Z}^2$'dir. $h$'nin çekirdeği komütatör alt grubudur. $a$'nın üslerinin toplamı $0$ ve $b$'nin üslerinin toplamı $0$ olan kelimelerden oluşur; örneğin $a b a^{-1} b^{-1}$ ve $a^2 b a^{-2} b^{-1}$.
:::

::: solution exr:shom-klein-again
1. Köşeleri $P_0 = (0, 0)$, $P_1 = (1, 0)$, $P_2 = (1, 1)$ ve $P_3 = (0, 1)$ diye adlandırın. Saat yönünün tersine okunan $a a b b$ kelimesi, $a$'yı $P_0$'dan $P_1$'e ve $P_1$'den $P_2$'ye, $b$'yi $P_2$'den $P_3$'e ve $P_3$'ten $P_0$'a koyar. $P_0 P_2$ boyunca bölün. $P_0 P_2 P_3$ üçgeninde $P_2 \to P_3 \to P_0$ okları vardır. Köşegen $P_0$'dan $P_2$'ye yönelikse üç ok bir çevrim boyunca döner. $P_2$'den $P_0$'a yönelikse $P_0 P_1 P_2$ üçgeninde $P_0 \to P_1 \to P_2 \to P_0$ çevrimi vardır. Öteki köşegen de aynı biçimde başarısız olur. $O$ merkeziyle dört üçgeni alın: $T_0 = [P_0, P_1, O]$, $T_1 = [P_1, P_2, O]$, $T_2 = [P_2, P_3, O]$ ve $T_3 = [P_3, P_0, O]$. Karenin köşeleri tek bir $v$ köşesidir ve merkeze giden ayrıtlar $v$'den $O$'ya giden dört $e_0, \ldots, e_3$ ayrıtıdır. Her üçgenin sırası kenarlarındaki oklarla uyuşur, dolayısıyla bu bir Delta kompleksidir.
2. Yüzler $\partial T_0 = e_1 - e_0 + a$, $\partial T_1 = e_2 - e_1 + a$, $\partial T_2 = e_3 - e_2 + b$ ve $\partial T_3 = e_0 - e_3 + b$ verir. Ayrıca $\partial e_i = O - v$ ve $\partial a = \partial b = 0$'dır. Demek ki $r_1 = 1$ ve $H_0 \cong \mathbb{Z}$'dir. $\sum m_i T_i$ bir çevrimse $a$ ve $e_1$'in katsayıları $m_0 + m_1 = 0$ ve $m_0 = m_1$ verir, dolayısıyla $m_0 = m_1 = 0$ ve sonra $m_2 = m_3 = 0$ olur. Demek ki $H_2 = 0$ ve $r_2 = 4$'tür ve $b_1 = 6 - 1 - 4 = 1$'dir. Çevrimlerin tabanı $a$, $b$, $e_1 - e_0$, $e_2 - e_1$, $e_3 - e_2$'dir. İlk üç sınır, son üç taban vektörünü $-a$, $-a$ ve $-b$ olarak ifade eder. O zaman dördüncüsü $2a + 2b = 0$ olur. Demek ki, @prop:shom-klein önermesindeki gibi, $H_1 \cong \langle a, b \mid 2(a + b) \rangle \cong \mathbb{Z} \oplus \mathbb{Z}/2$'dir.
3. $a + b$ çevriminin mertebesi $2$'dir: alt kenar ve ardından üst kenardır, yani $v$'de iki ilmektir. İki katı $\partial (T_0 + T_1 + T_2 + T_3)$'tür.
:::

::: solution exr:shom-chain-homotopic
1. $s = 0$ ile $f \simeq f$ olur. $s$, $f \simeq f'$ veriyorsa $-s$, $f' \simeq f$ verir. $s$, $f \simeq f'$ ve $s'$, $f' \simeq f''$ veriyorsa $\partial (s + s') + (s + s') \partial = (f' - f) + (f'' - f') = f'' - f$ olur.
2. $g \partial = \partial g$ olduğundan $\partial (g s) + (g s) \partial = g (\partial s + s \partial) = g f' - g f$ elde ederiz.
3. $0$'dan birim dönüşüme bir homotopi, $s_0(1) = k$ olan bir $s_0 \colon C_0 \to C_1$ dönüşümüdür. $0$ derecesinde $\partial_1 s_0 (1) = 2k = 1$ verirdi; bunun tam sayı çözümü yoktur. Demek ki böyle bir homotopi yoktur. $\partial_1$ birebir olduğundan $H_1(C) = 0$'dır ve iki dönüşüm de onun üzerinde $0$ indükler. Ama $H_0(C) = \mathbb{Z}/2$'dir; orada birim dönüşüm birim dönüşümü, $0$ ise $0$'ı indükler. Bu, @prop:shom-chain-homotopy ile uyuşur.
:::

::: solution exr:shom-reduced-point
1. $n \ge -1$ için her $C_n$, üreteci sabit simpleks olan $\mathbb{Z}$'dir. $\partial_n$ dönüşümü $\sum_{i=0}^{n} (-1)^i$'dir; bu, tek $n$ için $0$, çift $n \ge 2$ için $1$'dir ve $\partial_0 = \varepsilon$ birim dönüşümdür. Demek ki kompleks $\cdots \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0$'dır. Her yerde iki dönüşümden biri bir izomorfizma, öteki $0$'dır. Demek ki her yerde çekirdek görüntüye eşittir ve kompleks tamdır.
2. $n \ge 1$ için iki kompleks $n - 1$, $n$ ve $n + 1$ derecelerinde aynıdır, dolayısıyla $\tilde{H}_n(X) = H_n(X)$'tir. Ayrıca $H_0(X) \cong \tilde{H}_0(X) \oplus \mathbb{Z}$'dir ve $X \ne \emptyset$ için $\varepsilon$ örten olduğundan $\tilde{H}_{-1}(X) = 0$'dır. Demek ki bütün indirgenmiş gruplar, ancak ve ancak $H_0(X) \cong \mathbb{Z}$ ve $n \ge 1$ için $H_n(X) = 0$ ise sıfırdır. @thm:shom-h0 gereğince $H_0(X) \cong \mathbb{Z}$, $X$'in tek bir yol bileşeni olduğu anlamına gelir.
3. $i$, $\{ x_0 \}$'ın içerme dönüşümü ve $r$ sabit dönüşüm olsun; yani $r \circ i$ birim dönüşümdür. O zaman zincir kompleksleri olarak $C(X) = \operatorname{im} i_\sharp \oplus \ker r_\sharp$ ve $C(X) / C(\{ x_0 \}) \cong \ker r_\sharp$ olur. Demek ki homolojisi $r_* \colon H_n(X) \to H_n(\{ x_0 \})$'ın çekirdeğidir. $n \ge 1$ için varış grubu $0$'dır ve çekirdek $H_n(X) = \tilde{H}_n(X)$'tir. $n = 0$ için $r_*$ dönüşümü her $[x]$ sınıfını $1$'e gönderir, dolayısıyla $\varepsilon$'un $H_0(X)$ üzerinde indüklediği dönüşümdür. Çekirdeği $\ker \varepsilon / B_0(X) = \tilde{H}_0(X)$'tir.
:::

::: solution exr:shom-mobius
1. Karenin köşeleri iki köşe oluşturur: $v = (0, 0) = (1, 1)$ ve $w = (1, 0) = (0, 1)$. $b$, $v$'den $w$'ye giden ve $(1, 1)$'den $(1, 0)$'a giden sağ kenara yapıştırılan sol kenar olsun. $e$, $v$'den $w$'ye giden alt kenar, $f$, $w$'den $v$'ye giden üst kenar ve $c$, $(0, 0)$'dan $(1, 1)$'e giden köşegen, yani $v$'deki bir ilmek olsun. $\sigma = [(0, 0), (1, 1), (1, 0)]$ ve $\tau = [(0, 0), (0, 1), (1, 1)]$ üçgenlerinin yüzleri bu oklarla uyuşur, dolayısıyla bu bir Delta kompleksidir.
2. $\partial b = \partial e = w - v$, $\partial f = v - w$ ve $\partial c = 0$'dır, dolayısıyla $H_0 \cong \mathbb{Z}$ ve $r_1 = 1$'dir. Yüzler $\partial \sigma = b - e + c$ ve $\partial \tau = f - c + b$ verir. Çevrimlerin tabanı $b - e$, $b + f$, $c$'dir ve bu tabanda $\partial \sigma = (b - e) + c$ ve $\partial \tau = (b + f) - c$'dir. Bu iki vektör ve $c$ bir taban oluşturur, dolayısıyla $H_1 \cong \mathbb{Z}$'dir ve onu $c$ üretir. İki sınır bağımsızdır, dolayısıyla $H_2 = 0$'dır.
3. @ex:htpy-mobius gereğince şeridin orta çemberi üzerine bir deformasyon retraksiyonu vardır. Demek ki @thm:shom-homotopy-invariance ve @cor:shom-h1-examples, bulunduğu gibi, $H_1 \cong \mathbb{Z}$ verir. Şeridin kenarı $e + f$ çevrimidir ve sınırlar modülünde $e + f = (b + c) + (c - b) = 2c$'dir. Demek ki kenar, üretecin iki katına homologdur.
:::

::: solution exr:shom-dunce-hat
1. Üçgenin köşelerini $P_0$, $P_1$, $P_2$ diye adlandırın. Son $a^{-1}$ harfi $P_2$'den $P_0$'a geri gittiğinden, kelime $a$'yı $P_0$'dan $P_1$'e, $P_1$'den $P_2$'ye ve $P_0$'dan $P_2$'ye koyar. Üç ok $P_0 < P_1 < P_2$ sırasıyla uyuşur. Demek ki $T = [P_0, P_1, P_2]$ üçgeninin bölünmesi gerekmez ve bir köşesi, bir ayrıtı ve $d_0 T = d_1 T = d_2 T = a$ olan bir üçgeni olan bir Delta kompleksi elde ederiz.
2. $\partial a = 0$ ve $\partial T = a - a + a = a$'dır. Demek ki $H_0 \cong \mathbb{Z}$, $H_1 = \mathbb{Z} a / \mathbb{Z} a = 0$'dır ve $\partial (m T) = m a$ olduğundan $H_2 = 0$'dır.
3. @prop:cw-presentation $\pi_1 = \langle a \mid a a a^{-1} \rangle = \langle a \mid a \rangle = 1$ verir, dolayısıyla @thm:shom-hurewicz gereğince $H_1 = 0$'dır. Büzülebilir bir uzay bir noktanın homolojisine sahiptir ve bu, madde 2 ile uyuşur.
:::

::: solution exr:shom-compute-snf
1. Program simit için $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$, projektif düzlem için $\mathbb{Z}$, $\mathbb{Z}/2$, $0$ ve $4$-simpleksin sınırı için $\mathbb{Z}$, $0$, $0$, $\mathbb{Z}$ yazdırır. `homology_test.go` dosyasındaki `TestTriangulations` testi bu değerleri kontrol eder.
2. Simit için $D_1$'in altı, $D_2$'nin on üç tane $1$ değişmez çarpanı vardır. Projektif düzlem için $D_1$'in beş tane $1$ çarpanı, $D_2$'nin dokuz tane $1$ çarpanı ve bir tane $2$ çarpanı vardır. $4$-simpleksin sınırı için $c = (5, 10, 10, 5)$'tir ve ranklar $4$, $6$, $4$'tür; bütün çarpanlar $1$'dir. Simidin Euler karakteristiği $7 - 21 + 14 = 0 = 1 - 2 + 1$'dir. Projektif düzlem için $6 - 15 + 10 = 1 = 1 - 0 + 0$'dır. $4$-simpleksin sınırı için $5 - 10 + 10 - 5 = 0 = 1 - 0 + 0 - 1$'dir.
3. Her ayrıt ikinci bir üçgende de bulunduğundan sayılar $c = (7, 21, 13)$ olur. Simidin $2$-çevrimleri yalnızca $14$ üçgenin hepsinin işaretli toplamının katlarıdır ve bunlardan sıfırdan farklı olan hiçbiri çıkarılan üçgenden kaçınmaz. Demek ki $Z_2 = 0$, $b_2 = 0$ ve $r_2 = 13$'tür. $r_1 = 6$ rankı değişmez, dolayısıyla $b_1 = 21 - 6 - 13 = 2$ kalır. Bir açık üçgeni çıkarılmış simit, iki çemberin kama toplamına homotopi denktir ve $\chi = 7 - 21 + 13 = -1 = 1 - 2$'dir.
:::

::: solution exr:shom-prism-proof
1. $G = F \circ (\sigma \times \mathrm{id})$ olsun ve $G \circ [\ldots]$ için $[\ldots]$ yazın. O zaman $P \sigma = [v_0, w_0, w_1] - [v_0, v_1, w_1]$ olur. Sınırı şudur:
$$ \big( [w_0, w_1] - [v_0, w_1] + [v_0, w_0] \big) - \big( [v_1, w_1] - [v_0, w_1] + [v_0, v_1] \big) . $$
$[v_0, w_1]$ köşegeni sadeleşir. Burada $[w_0, w_1] = g \circ \sigma$ ve $[v_0, v_1] = f \circ \sigma$'dır. Yan kenarlar $[v_0, w_0] = P(\sigma(e_0))$ ve $[v_1, w_1] = P(\sigma(e_1))$'dir ve $P \partial \sigma = [v_1, w_1] - [v_0, w_0]$'dır. Toplam $\partial P \sigma + P \partial \sigma = g \circ \sigma - f \circ \sigma$ olur.
2. Şimdi $Q_0 = [v_0, w_0, w_1, w_2]$, $Q_1 = [v_0, v_1, w_1, w_2]$ ve $Q_2 = [v_0, v_1, v_2, w_2]$ ile $P \sigma = Q_0 - Q_1 + Q_2$'dir. On iki yüz, $\partial P \sigma$'daki işaretleriyle şunlardır:
$$ \begin{aligned} & [w_0, w_1, w_2] - [v_0, w_1, w_2] + [v_0, w_0, w_2] - [v_0, w_0, w_1] \\ & - [v_1, w_1, w_2] + [v_0, w_1, w_2] - [v_0, v_1, w_2] + [v_0, v_1, w_1] \\ & + [v_1, v_2, w_2] - [v_0, v_2, w_2] + [v_0, v_1, w_2] - [v_0, v_1, v_2] . \end{aligned} $$
İçteki iki yüz, $[v_0, w_1, w_2]$ ve $[v_0, v_1, w_2]$, sadeleşir. $\sigma$'nın üç ayrıtına uygulanan madde 1 gereğince
$$ P \partial \sigma = [v_1, w_1, w_2] - [v_1, v_2, w_2] - [v_0, w_0, w_2] + [v_0, v_2, w_2] + [v_0, w_0, w_1] - [v_0, v_1, w_1] . $$
Bu, prizmanın yan yüzeylerindeki altı yüzü götürür. Geriye $[w_0, w_1, w_2] - [v_0, v_1, v_2] = g \circ \sigma - f \circ \sigma$ kalır.
3. $z$ bir $1$-çevrim olsun. Doğrusal olarak genişletilen madde 1, $g_\sharp z - f_\sharp z = \partial P z + P \partial z = \partial P z$ verir. Demek ki $H_1$'de $g_*[z] = f_*[z]$ olur. Madde 2 aynı sonucu $H_2$ için verir.
:::

::: solution exr:shom-hurewicz-proof
1. @thm:shom-hurewicz teoreminin ispatı $\Phi$'nin $B_1(X)$ üzerinde sıfır olduğunu gösterir. Demek ki $\Phi$'nin $Z_1(X)$'e kısıtlaması $Z_1(X) / B_1(X) = H_1(X)$ üzerinden çarpanlara ayrılır.
2. $\gamma_{x_0}$'ı sabit alın. $x_0$'daki bir $f$ ilmeği için, $\langle f \rangle \simeq_p f$ olduğundan, $\bar{\Phi} \bar{h} (q[f]) = \Phi(f) = q[\langle f \rangle] = q[f]$ olur.
3. $z = \sum_k m_k \sigma_k$ bir çevrim olsun. O zaman $\bar{\Phi}[z] = \sum_k m_k \, q[\langle \sigma_k \rangle]$ olur ve $h$'nin örten olduğunun ispatındaki hesap $\bar{h} \bar{\Phi} [z] = h \big( \prod_k [\langle \sigma_k \rangle]^{m_k} \big) = [z]$ verir.
4. $\gamma'_x$ başka yollar olsun ve $\lambda(x) = q[\gamma'_x \cdot \bar{\gamma}_x]$ alın; bu, $x_0$'daki bir ilmeğin sınıfıdır. $x$'ten $y$'ye giden $\sigma$ için $\gamma'_x \cdot \sigma \cdot \bar{\gamma}'_y \simeq_p (\gamma'_x \cdot \bar{\gamma}_x) \cdot (\gamma_x \cdot \sigma \cdot \bar{\gamma}_y) \cdot (\gamma_y \cdot \bar{\gamma}'_y)$ olur. Demek ki $\Phi'(\sigma) = \Phi(\sigma) + \lambda(x) - \lambda(y)$'dir. $\lambda$'yı doğrusal olarak $C_0(X)$'e genişletin. O zaman $\Phi' = \Phi - \lambda \circ \partial$ olur ve ikisi çevrimler üzerinde aynıdır.
:::

::: solution exr:shom-torus-ranks
1. $21 = \binom{7}{2}$ olduğundan $7$ köşenin herhangi ikisi bir ayrıt gerer. Demek ki $1$-iskelet tam çizgedir ve bu çizge bağlantılıdır. O zaman $b_0 = 1 = 7 - r_1$ olur, dolayısıyla $r_1 = 6$'dır.
2. Her ayrıt tam iki üçgendedir. $\partial z$'de bir ayrıtın katsayısı $\pm m \pm m'$'dür; burada $m$ ve $m'$ iki üçgeninin katsayılarıdır. Demek ki bir çevrim için $m' = \pm m$'dir. $0$ köşesindeki altı üçgen $\{0, 1, 3\}$, $\{0, 2, 3\}$, $\{0, 2, 6\}$, $\{0, 4, 6\}$, $\{0, 4, 5\}$ ve $\{0, 1, 5\}$'tir. Bu devirli sırada her biri bir sonrakiyle bir ayrıt paylaşır. $i \mapsto i + 1$ dönüşümü aynısını her köşe için verir. Bir ayrıt, uçlarının her birinde bir üçgende bulunur ve $1$-iskelet madde 1 gereğince bağlantılıdır. Demek ki herhangi iki üçgeni, ortak ayrıtları olan bir üçgenler zinciri birleştirir. Demek ki bir çevrimi tek bir katsayı belirler ve $Z_2$'nin rankı en çok $1$'dir. @thm:shom-simplicial-singular ve @prop:shom-torus gereğince $H^\Delta_2 \cong H_2(T^2) \cong \mathbb{Z}$ olduğundan rank $1$'dir. Demek ki $r_2 = 14 - 1 = 13$'tür.
3. $b_1 = 21 - 6 - 13 = 2$'dir. @thm:shom-simplicial-singular ve @cor:shom-h1-examples gereğince $H^\Delta_1 \cong H_1(T^2) \cong \mathbb{Z}^2$'dir ve bunun burulması yoktur. Demek ki $D_2$'nin bütün değişmez çarpanları $1$'dir.
:::

::: solution exr:shom-genus-two
1. Köşeleri $P_0, \ldots, P_7$ diye adlandırın. Sekizgenin bütün köşeleri tek bir köşedir. $i = 2, \ldots, 6$ için $P_0$'dan $P_i$'ye giden $u_i$ köşegenleri boyunca bölün ve her köşegeni $P_0$'dan dışarı yöneltin. $P_0$'daki kenarlar, $P_0$'dan $P_1$'e giden $a_1$ ve $P_0$'dan $P_7$'ye giden $b_2$'dir; bunlar da $P_0$'dan dışarı yöneliktir. Demek ki her $P_0 P_i P_{i+1}$ üçgeninde $P_0$ köşesi birinci gelir. Öteki iki köşenin sırasını karşı kenar belirler. Bu, $1$ köşesi, $4 + 5 = 9$ ayrıtı ve $6$ üçgeni olan bir Delta kompleksi verir.
2. $u_1 = a_1$ ve $u_7 = b_2$ alın. $i = 1, \ldots, 6$ için $\ell_i$, $P_i P_{i+1}$ kenarındaki harf ve $\eta_i = \pm 1$ onun üssü olsun. $T_i$, $P_0 P_i P_{i+1}$ üzerindeki üçgen ve $y_i = \eta_i T_i$ olsun. O zaman $\partial y_i = \eta_i \ell_i + u_i - u_{i+1}$ olur, dolayısıyla
$$ \partial y_1 = a_1 + b_1 - u_2 , \quad \partial y_2 = u_2 - a_1 - u_3 , \quad \partial y_3 = u_3 - b_1 - u_4 , $$
$$ \partial y_4 = u_4 + a_2 - u_5 , \quad \partial y_5 = u_5 + b_2 - u_6 , \quad \partial y_6 = u_6 - a_2 - b_2 . $$
Bütün ayrıtlar çevrimdir. İlk beş bağıntı $u_2, \ldots, u_6$'yı $a_1$, $b_1$, $a_2$, $b_2$ cinsinden ifade eder ve o zaman altıncısı zaten sağlanır. Demek ki $H_1 \cong \mathbb{Z}^4$'tür, tabanı $a_1, b_1, a_2, b_2$'dir ve $r_2 = 5$'tir. $y_1 + \cdots + y_6$ toplamının sınırı $0$'dır, dolayısıyla $H_2 \cong \mathbb{Z}^{6 - 5} = \mathbb{Z}$'dir. Ayrıca $H_0 \cong \mathbb{Z}$'dir.
3. $\chi = 1 - 9 + 6 = -2 = 1 - 4 + 1$'dir; bu, tablodaki gibi, $g = 2$ için $2 - 2g$'dir.
:::

::: solution exr:shom-poincare1900
1. $D_n$'nin $d_i$ değişmez çarpanlarıyla ve $U$ ve $V$ unimodüler olmak üzere $D_n = U \operatorname{diag}(d_1, \ldots, d_{r_n}, 0, \ldots) V$ yazın. Determinantları $\pm 1$'dir, dolayısıyla $p$ modülünde tersinir kalırlar. Demek ki $D_n$'nin $\mathbb{Z}/p$ üzerindeki rankı, $p$'ye bölünmeyen $d_i$'lerin sayısıdır. @thm:shom-snf-homology gereğince $D_n$'nin $d_i > 1$ çarpanları $H_{n-1}$'in burulma katsayılarıdır. Demek ki bu rank $r_n - t_{n-1}(p)$'dir. O zaman $b_n^{(p)} = c_n - (r_n - t_{n-1}(p)) - (r_{n+1} - t_n(p)) = b_n + t_n(p) + t_{n-1}(p)$ olur.
2. $\mathbb{R}P^2$ için $b = (1, 0, 0)$'dır ve $H_1$'de $\mathbb{Z}/2$ burulması vardır. Demek ki $b^{(2)} = (1, 1, 1)$ ve $b^{(3)} = (1, 0, 0)$'dır. Klein şişesi için $b = (1, 1, 0)$'dır ve $H_1$'de $\mathbb{Z}/2$ burulması vardır. Demek ki $b^{(2)} = (1, 2, 1)$ ve $b^{(3)} = (1, 1, 0)$'dır.
3. Her $t_n(p)$ zıt işaretlerle iki kez geçtiğinden $\sum_n (-1)^n (t_n(p) + t_{n-1}(p)) = 0$'dır.
4. $2$ asalı: $b_1^{(2)}(\mathbb{R}P^2) = 1$'dir, bir nokta için ise $b_1^{(2)} = 0$'dır.
:::

::: solution exr:shom-noether1925
1. $f(z) = z^2$ olsun. Çevresinde bir kez dolanan $\omega_1$ ilmeği $\omega_2$'ye gider ve @lem:shom-paths lemmasının 3. maddesi $\omega_2 \sim \omega_1 + \omega_1$ verir. Demek ki $f_*[\omega_1] = 2 [\omega_1]$'dir ve $f_*$, $2$ ile çarpmadır. Betti sayıları iki tarafta da $b_1 = 1$'dir. Birim dönüşüm için de $f$ için de aynıdırlar, dolayısıyla $f$'yi görmezler.
2. $i_*$, $H_1(S^1)$'in üretecini $[a]$'ya gönderir, dolayısıyla $[a]$, $[b]$ tabanında $i_*(m) = (m, 0)$'dır. $q$ dönüşümü $a$'yı çemberin çevresinde bir kez dolaştırır ve $b$'yi bir noktaya gönderir, dolayısıyla $q_*(m, n) = m$'dir. Ayrıca $q \circ i$ birim dönüşüm olduğundan $q_* \circ i_*$ da birim dönüşümdür.
3. $2x = 0$ ise $\mathbb{Z}$'de $2 f_*(x) = 0$ olur, dolayısıyla $f_*(x) = 0$'dır. @prop:shom-klein önermesindeki yapıştırmayla $(s, t) \mapsto e^{2 \pi i s}$ dönüşümü iyi tanımlıdır, çünkü $(0, t)$ ve $(1, 1 - t)$ aynı noktaya gider. Lifleri $s = \mathrm{const}$ çemberleridir. $a$'yı çemberin çevresinde bir kez dolaştırır, dolayısıyla $f_*[a]$ bir üreteçtir ve $f_*$ örtendir.
4. Bir izomorfizma, gruplar arasında bir dönüşümdür ve teorem, $X$'e göre doğal olan belirli bir izomorfizma verir. Sayılar yalnızca iki grubun izomorfizma tiplerini kaydeder. Hangi sınıfların birbirine karşılık geldiğini, dönüşümlerin nasıl etki ettiğini ya da değişmeli olmadığında $\pi_1$'in ne olduğunu söyleyemezler.
:::
