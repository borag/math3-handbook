---
title: "Lefschetz sabit nokta teoremi"
source: content/G5-algebraic-topology/12-lefschetz/index.md
source_hash: "90787a0d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir uzayın kendisine giden bir dönüşümü her noktayı yerinden oynatabilir ya da bazı noktaları sabit bırakabilir. Bu bölüm yanıtı homolojiden okur. Çemberin $z \mapsto z^3$ dönüşümü iki noktayı, $1$ ve $-1$'i sabit bırakır. Açıların karesi üzerine çizildiğinde grafiği köşegeni iki kez keser (@fig:lef-opening) ve $2$ sayısı, homoloji üzerindeki izlerin $1 - 3$ toplamının mutlak değeridir.

::: figure fig:lef-opening {fig=g5-lef-opening width=0.55}
Çemberin $z \mapsto z^3$ dönüşümü, açılar üzerinde çizilmiş olarak: $e^{2 \pi i t}$ noktası $e^{2 \pi i \cdot 3t}$'ye gider, dolayısıyla grafik, $0 \le t < 1$ için $1$ modülünde $3 t$'dir. Köşegeni $t = 0$ ve $t = \frac{1}{2}$'de keser. $(0, 0)$ ve $(1, 1)$ köşeleri, ikililerin simidinin aynı noktasıdır.
:::

Kısım 12.1 bazı dönüşümlerin sabit noktalarını elle sayar. Kısım 12.2 $L(f)$ Lefschetz sayısını rasyonel homoloji üzerindeki izlerle tanımlar ve onu hücrelerin hesapladığını ispatlar. Kısım 12.3 simpleksel komplekslerin bir dönüşümünün yerine bir simpleksel dönüşüm koyar. Kısım 12.4 teoremi ispatlar: $L(f) \neq 0$ ise $f$'nin bir sabit noktası vardır. Kısım 12.5 bir simidin doğrusal dönüşümlerinin sabit noktalarını sayar ve Kısım 12.6 teoremi Euler karakteristiği hakkında ifadelere dönüştürür. Kısım 12.7 periyodik noktaları sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dönüşümün Lefschetz sayısını, homoloji üzerindeki etkisinden ya da hücresel bir zincir dönüşümünden, elle ve Go paketi `lefschetz` ile hesaplamak;
- Hopf iz formülünü ve simpleksel yaklaşım teoremini ispatlamak;
- Lefschetz sabit nokta teoremini ispatlamak ve ondan Brouwer teoremini ve $\mathbb{R}P^{2n}$ ile $\mathbb{C}P^{2n}$'nin sabit nokta özelliğini çıkarmak;
- $T^n$ simidinin bir doğrusal dönüşümünün sabit noktalarını $|\det(I - A)|$ ile saymak;
- $\chi \neq 0$ olan bir uzay üzerindeki bir akışın bir sabit noktası olduğunu göstermek ve sonlu grupların küreler üzerindeki serbest etkilerini sınırlamak.

## Ön koşullar

Bölüm 8'den derecelere ve yerel derecelere (@def:cell-degree, @thm:cell-degree-properties, @lem:cell-local-sum), antipodal dönüşüme (@prop:cell-antipodal), hücresel dönüşümlere ve onların zincir dönüşümlerine (@def:cell-cellular-map) ve Euler karakteristiğine (@thm:cell-euler-invariance, @prop:cell-covering-euler) ihtiyacınız var. Bölüm 10'dan $\mathbb{C}P^n$ ve $T^n$'nin halkalarına (@thm:cup-projective, @prop:cup-tn), Bölüm 9'dan evrensel katsayı teoremine (@thm:coh-uct-homology) ihtiyacınız var. Bölüm 7'den barisentrik altbölüntüye (@def:exc-subdivision, @lem:exc-diameter), Bölüm 6'dan simpleksel komplekslere (@def:shom-simplicial-complex) ihtiyacınız var. A1'den ize (@def:trace), A3'ten Smith normal biçimine (@thm:fab-smith), N3'ten Lebesgue sayısına (@thm:cpt-lebesgue-number) ihtiyacınız var.
