---
title: "Bağlantı: pürüzsüz yönlendirmeler ve de Rham"
source: content/G5-algebraic-topology/11-poincare-duality/07-pdual-link-g4.md
source_hash: "79a9ea46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4 pürüzsüz manifoldları haritalarla yönlendirir ve diferansiyel formların integralini alır. Bu kısım o teoriyi bu bölümün homolojik teorisiyle karşılaştırır. Sonraki bölümler ona bağlı değildir.

## İki tür yönlendirme {#sec:pdual-link-orientation link=G4}

$M$, @def:stk-orientation anlamında bir yönlendirmesi olan pürüzsüz bir $n$-manifold olsun. $H_n(\mathbb{R}^n \mid 0)$'ın, standart simpleksin verdiği $g$ üretecini sabitleyin. Pozitif bir $(U, x)$ haritası ve $p \in U$ için, eksizyon ve $x(p)$ kadar öteleme $g$'yi $H_n(M \mid p)$'nin bir $\mu_p$ üretecine taşır. Bir $A$ doğrusal dönüşümü $H_n(\mathbb{R}^n \mid 0)$ üzerinde $\det A$'nın işaretiyle etki eder, çünkü $GL_n(\mathbb{R})$'nin iki yol bileşeni vardır ve bir yansımanın derecesi $-1$'dir. $0$'ı sabit bırakan bir difeomorfizma, $0$'daki türevi gibi etki eder. İki pozitif harita, Jacobi determinantı pozitif olan bir dönüşüm kadar farklıdır, dolayısıyla aynı $\mu_p$'yi verirler. $\mu_p$ sınıfları yerel olarak tutarlıdır, çünkü aynı harita bütün bir yuvar için kullanılır. Demek ki pürüzsüz bir yönlendirme homolojik bir yönlendirme verir.

Tersine, homolojik bir yönlendirme, tanım kümesi bağlantılı olan bir haritayı, her $\mu_p$'yi $g$'ye ya da $- g$'ye göndermesine göre, pozitif ya da negatif yapar. Demek ki pürüzsüz bir manifold üzerinde iki yönlendirilebilirlik kavramı aynıdır. @def:stk-orientation-cover tanımındaki yönlendirme çift örtüsü, her $p$ üzerinde aynı iki noktayla, @prop:pdual-orientation-cover önermesindeki $\hat{M}$ örtüsüdür. @prop:stk-double-cover onun yönlendirilmiş olduğunu gösterir.

## İntegraller ve temel sınıf {#sec:pdual-link-integration link=G4}

$M$ kompakt, bağlantılı, yönlendirilmiş, pürüzsüz ve sınırsız bir $n$-manifold olsun. @thm:drc-de-rham gereğince $M$'nin de Rham kohomolojisi $H^\bullet(M; \mathbb{R})$'ye izomorftur ve kama çarpımı kup çarpımı olur. Bu izomorfizma altında
$$ \int_M \omega = \langle [\omega], [M] \rangle , $$ {#eq:pdual-integral}
olur; burada $[M] \in H_n(M; \mathbb{R})$ yönlendirmenin temel sınıfıdır. @thm:drc-top-cohomology ve @thm:pdual-top-homology gereğince iki taraf da boyutu $1$ olan bir uzay üzerinde doğrusal dönüşümlerdir. Desteği pozitif bir haritanın küçük bir yuvarının içinde ve integrali $1$ olan bir form iki tarafta da $1$ verir.

O zaman @eq:drc-poincare-pairing şu olur:
$$ \int_M \omega \wedge \eta = \langle [\omega] \smile [\eta], [M] \rangle . $$
Demek ki G4'ün ispatsız ifade ettiği @prop:drc-poincare-duality, $R = \mathbb{R}$ ile @thm:pdual-pairing teoreminin 1. maddesidir. G4'ün alıntıladığı ispat, kompakt destekli formları ve iyi bir örtü üzerinde Mayer-Vietoris'i kullanır; bu, @lem:pdual-mv lemmasındakiyle aynı tümevarımdır. @thm:drc-top-cohomology teoreminin, yönlendirilebilir olmayan bir $M$ için $H^n = 0$ olduğunu söyleyen 2. maddesi, @thm:pdual-top-homology teoreminin 2. maddesinden çıkar. Gerçekten, $\mathbb{R}$ üzerinde @thm:coh-uct, $H^n(M; \mathbb{R}) \cong \operatorname{Hom}(H_n(M), \mathbb{R}) \oplus \operatorname{Ext}(H_{n-1}(M), \mathbb{R})$ verir. Birinci terim $0$'dır; $H_{n-1}(M)$ sonlu üreteçli ve $\mathbb{R}$ bölünebilir olduğundan ikinci terim de $0$'dır.

## Mod 2 derece {#sec:pdual-link-degree link=G4}

$F \colon M \to N$, $N$ bağlantılı olmak üzere, kapalı $n$-manifoldların pürüzsüz bir dönüşümü olsun. O zaman, @thm:pdual-fundamental-class teoremindeki temel sınıflarla, $H_n(N; \mathbb{Z}/2) \cong \mathbb{Z}/2$'de $F_* [M] = d \, [N]$'dir. Bu, $\mathbb{Z}$ yerine $\mathbb{Z}/2$ ile @def:cell-degree tanımındaki derecedir. $d$'nin @def:pou-mod2-degree tanımındaki mod 2 derece olduğunu iddia ediyoruz.

Ters görüntüleri $x_1, \ldots, x_r$ olan bir $y$ regüler değeri alın. $x_i$'lerin çevresinde, $F$'nin $y$'nin çevresindeki bir yuvar üzerine difeomorfik olarak gönderdiği ayrık $B_i$ yuvarları seçin. @thm:pdual-top-homology gereğince $[N]$, $H_n(N \mid y; \mathbb{Z}/2)$'nin üretecine gider. $[M]$'nin $H_n(M \mid \{ x_1, \ldots, x_r \}; \mathbb{Z}/2)$'deki görüntüsü, eksizyon gereğince, her $B_i$ için bir tane olmak üzere yerel üreteçlerin toplamıdır. Her biri $y$'deki üretece gider. Demek ki $2$ modülünde $d \equiv r$'dir. $F_*$ yalnızca $F$'nin homotopi sınıfına bağlı olduğundan, bu, $N$ kapalı iken @thm:pou-mod2-degree teoremini yeniden ispatlar. Yönlendirmelerle ve $\mathbb{Z}$ ile aynı argüman, $x_i$'leri Jacobi determinantlarının işaretleriyle sayar.
