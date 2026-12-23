---
title: "Bağlantı: ℂ üzerinde batırmalar"
source: content/G13-schemes/10-smooth-morphisms/11-smo-link-g4.md
source_hash: "754aba8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, G4'ten manifoldları bilen okurlar içindir. Sonraki hiçbir bölüm ona bağlı değildir.

## Pürüzsüz morfizmalar ve batırmalar {#sec:smo-link-g4-submersions link=G4}

Bu kısımdaki bütün şemalar $\mathbb{C}$ üzerinde sonlu tiplidir. $X = V(h_1, \dots, h_m) \subseteq \mathbb{A}^N_{\mathbb{C}}$ için kapalı noktaların $X(\mathbb{C})$ kümesi $\mathbb{C}^N$'nin bir alt kümesidir ve alışılmış topolojiyi taşır. Böyle iki şema arasındaki bir morfizma polinomlarla verilir, dolayısıyla karmaşık noktalar üzerinde süreklidir. Bu yüzden topoloji gömmeye bağlı değildir ve onu bütün $X$'ler için yapıştırabiliriz. $X$, $\mathbb{C}$ üzerinde pürüzsüz ise $X(\mathbb{C})$ bir karmaşık manifolddur. Afin varyeteler için bu, G7'nin Kısım 5.8'idir (@sec:tspc-link-g4). Göreli ifade şudur.

::: proposition prop:smo-submersion (Batırmalar) {lean="none: the statement compares with the submersions of G4, a link that is left to a later pass"}
$f : X \to S$, $\mathbb{C}$ üzerindeki pürüzsüz şemaların bir morfizması ve $x \in X(\mathbb{C})$ olsun. O zaman $f$, ancak ve ancak $X(\mathbb{C}) \to S(\mathbb{C})$ holomorf dönüşümü $x$'te bir batırma ise $x$'te pürüzsüzdür. Bu durumda, $x$'in yakınında ve uygun yerel koordinatlarda, $d$ göreli boyut olmak üzere, bir $\mathbb{C}^{e + d} \to \mathbb{C}^e$ izdüşümüdür. $f$, $x$'te étale ise $x$'in bir komşuluğundan bir açık küme üzerine biholomorf bir dönüşümdür.
:::

*Pürüzsüzden batırmaya.* $s = f(x)$'in yakınında $S = V(h) \subseteq \mathbb{C}^m$ olsun. $x$'in yakınında $X$, $S$ üzerinde, @eq:smo-standard biçimindeki gibi, $x_1, \dots, x_n$'de $f_1, \dots, f_r$ denklemleriyle verilsin. $f_i$'lerin katsayıları $c \in \mathbb{C}^m$ koordinatlarının polinomlarıdır. Demek ki $f_i$'leri $\mathbb{C}^m \times \mathbb{C}^n$ üzerinde polinomlar olarak görebiliriz. $(\partial f_i/\partial x_j)_{i, j \le r}$ matrisi $x$'te tersinirdir. N2, @thm:implicit-function gereğince $f_1 = \dots = f_r = 0$ denklemleri $x$'in yakınında, türevlenebilir bir $G$ dönüşümüyle,
$$ (x_1, \dots, x_r) = G(c, x_{r + 1}, \dots, x_n) $$
denklemine denktir. G7'deki gibi, türevi $\mathbb{C}$ üzerinde doğrusaldır, dolayısıyla $G$ holomorftur. Bu yüzden $x$'in yakınında $X(\mathbb{C})$ uzayı, $S(\mathbb{C})$'deki bir açık küme ile $\mathbb{C}^{n - r}$'deki bir açık kümenin çarpımıdır ve $f$ izdüşümdür. Bu bir batırmadır (G4, @def:sie-submersion). $n = r$ için yerel olarak biholomorftur.

*Batırmadan pürüzsüze.* İspatın bu parçası yalnızca cebir kullanır. $X(\mathbb{C})$'nin $x$'teki teğet uzayı $\Omega_{X/\mathbb{C}} \otimes \kappa(x)$'in dualidir. Demek ki $f$, ancak ve ancak $\Omega_{S/\mathbb{C}} \otimes \kappa(s) \to \Omega_{X/\mathbb{C}} \otimes \kappa(x)$ birebir ise $x$'te bir batırmadır. $t_1, \dots, t_e$, $S$'nin $s$'deki étale koordinatları olsun. O zaman $d(f^\flat(t_i))$'ler $x$'te bağımsızdır. $g_1, \dots, g_d$ fonksiyonlarını ekler ve $X$'in $x$'teki étale koordinatlarını elde ederiz (@thm:smo-etale-local). Demek ki $x$'in ve $s$'nin yakınında $X$ ve $S \times \mathbb{A}^d$'nin ikisi de $\mathbb{A}^{e + d}$ üzerinde étaledir. @exr:smo-etale-maps gereğince $(f, g) : X \to S \times \mathbb{A}^d$ morfizması étaledir. $S$'ye izdüşümle bileşkesi $f$'dir ve pürüzsüzdür.

Dışarıdan ne kullandık? N2'den gerçek fonksiyonlar için kapalı fonksiyon teoremini kullandık. Karmaşık analizden, türevi karmaşık doğrusal olan türevlenebilir bir dönüşümün holomorf olduğunu kullandık. G4'ten haritaları ve batırmaları kullandık. G4'ün rank teoremi (@thm:sie-rank-theorem) gereğince manifoldların her batırması yerel olarak bir izdüşümdür. Cebirsel geometride haritanın yerini bir étale morfizma alır (@thm:smo-etale-local), çünkü Zariski açık kümeleri haritalar için çok büyüktür.

::: example ex:smo-link-power (Kuvvet dönüşümü)
$\mathbb{G}_m$'den kendisine giden $z \mapsto z^n$ morfizması $\mathbb{C}$ üzerinde étaledir. Karmaşık noktalar üzerinde, hedefin her noktasının, üzerinde dönüşümün diskin $n$ kopyası olduğu küçük bir diski vardır. Zariski topolojisinde, $\mathbb{G}_m$ indirgenemez olduğundan, hedefin boş olmayan bir $U$ açık kümesinin ters görüntüsü her $n$ için her zaman bağlantılıdır.
:::

::: check chk:smo-link-g4
1. $\mathbb{C}^2$'den $\mathbb{C}$'ye giden $(x, y) \mapsto x^2 + y^2$, $(1, i)$'de bir batırma mıdır? Bu noktadan geçen lif hangi eğridir?
2. $\mathbb{R}$'den $\mathbb{R}$'ye giden $x \mapsto x^3$ dönüşümü bir homeomorfizmadır. $x \mapsto x^3$, $\mathbb{A}^1_{\mathbb{R}}$'nin bir morfizması olarak $0$'da étale midir?
:::
