---
title: Karesel karşılıklılık
source: content/T1-elementary-number-theory/04-reciprocity/index.md
source_hash: "59be47c3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tek sayı olan $p = 7$ ve $q = 11$ asallarını alın ve @fig:rcp-opening içindeki gibi $1 \leq x \leq 3$ ve $1 \leq y \leq 5$ olan $(x, y)$ kafes noktalarını çizin. $(0, 0)$ noktasından $(7/2, 11/2)$ noktasına çizilen köşegen hiçbir kafes noktasından geçmez. Köşegenin altında 8, üstünde 7 nokta kalır, toplam 15 nokta eder. Bu resim iki soruyu aynı anda karara bağlar: 7, 11 modülünde bir kare midir ve 11, 7 modülünde bir kare midir?

::: figure fig:rcp-opening {fig=t1-rcp-opening width=0.55}
$p = 7$ ve $q = 11$ için $1 \leq x \leq 3$, $1 \leq y \leq 5$ dikdörtgenindeki 15 kafes noktası. Eğimi $11/7$ olan köşegen 8 noktayı altta (mavi), 7 noktayı üstte (turuncu) bırakır. $3 \cdot 5 = 15$ toplamı tek sayı olduğu için $\left(\frac{7}{11}\right)$ ile $\left(\frac{11}{7}\right)$ farklıdır.
:::

Cevabı karesel karşılıklılık yasası verir. $p$ ve $q$ tek sayı olan iki asal olsun. İki asalın ikisi birden $\equiv 3 \pmod 4$ olmadıkça $\left(\frac{p}{q}\right)$ ve $\left(\frac{q}{p}\right)$ sembolleri eşittir; ikisi birden $\equiv 3 \pmod 4$ ise bu semboller ters işaretlidir. Euler yasayı tablolardan buldu, Legendre onu bugün kullandığımız biçimde ifade etti, Gauss ise onu 1796'da ilk kez ispatladı. Gauss ona temel teorem dedi ve yasanın sekiz ispatını verdi.

Bu bölüm yasayı ifade eder ve yasanın Legendre sembollerini karekök ve büyük kuvvetler olmadan nasıl hesapladığını gösterir. Sonra iki ispat veririz. Birincisi, yukarıdaki resimdeki gibi kafes noktalarını sayar ve Eisenstein lemmasını kullanır. İkincisi, Legendre sembolünün $\pm 1$ değerlerinin bir birim kökün kuvvetleriyle ağırlıklandırılmış toplamları olan Gauss toplamlarını kullanır ve $q$ modülünde polinomlarla çalışır. Jacobi sembolü, Legendre sembolünü tek sayı olan modüllere genişletir ve onu Öklid algoritması gibi hesaplar. Sonunda $n^2 + 1$ ve diğer polinomları bölen asallara ve Fermat sayıları için Pépin testine geliriz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- karesel karşılıklılık yasasını ve iki tamamlayıcı yasasını ifade etmek ve bunları Legendre sembollerini hesaplamak için kullanmak;
- verilen bir $a$'nın $p$ modülünde kare olduğu $p$ asallarını, $p$'nin $4|a|$ modülündeki sınıfları olarak bulmak;
- yasayı Eisenstein lemmasıyla kafes noktalarını sayarak ispatlamak;
- bir karesel Gauss toplamını hesaplamak, $g^2 = \left(\frac{-1}{p}\right) p$ eşitliğini ispatlamak ve yasayı Gauss toplamlarıyla ispatlamak;
- bir Jacobi sembolünü çarpanlara ayırmadan hesaplamak ve kare olmayan bir sayı için neden 1 olabileceğini bilmek;
- $n^2 + 1$, $n^2 - 2$ ve $n^2 + n + 1$ değerlerini bölen asalları betimlemek.

## Ön koşullar

Bölüm 3'ten [[quadratic-residue|karesel kalanlar]], [[legendre-symbol|Legendre sembolü]], [[euler-criterion|Euler ölçütü]], [[gauss-lemma-residues|Gauss lemması]], $\left(\frac{-1}{p}\right)$ ve $\left(\frac{2}{p}\right)$ değerleri (@thm:qres-supplements) ve @prop:qres-quadratic-sum içindeki toplam gerekir. Bölüm 1'den [[unit-mod-n|tersinir elemanlar]] ve [[polynomial-congruence|polinom denklikleri]] gerekir. F1'den [[congruence|denklikler]], [[euclidean-algorithm|Öklid algoritması]], [[fermat-little-theorem|Fermat'nın küçük teoremi]] ve [[binomial-coefficient|binom katsayıları]] gerekir. @sec:rcp-gauss-sums, okuldan bildiğiniz $e^{2\pi i k/p}$ karmaşık birim köklerini kullanır.
