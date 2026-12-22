---
title: "Bağlantı: bir veri kümesinde grup bulmak"
source: content/P4-stochastic-processes/04-mixing-first-look/08-mixt-link-c5.md
source_hash: "4d4faed1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bir zincirin iletkenliğini, C5'teki köşe kümelerinin iletkenliğiyle karşılaştırır. Sonraki hiçbir şey buna dayanmaz.

## Bir çizgeyi ikiye kesmek {#sec:mixt-clustering-link link=C5}

C5 Bölüm 9 verideki grupları arar. Benzer noktaları, ağırlıkları $w_{ij} \ge 0$ olan ayrıtlarla birleştirir ve çizgeyi az sayıda ayrıtın geçtiği yerden keser. Köşelerin bir $S$ kümesi için [[conductance|iletkenliği]] (@def:spc-conductance) şöyle tanımlar:
$$ \varphi(S) = \frac{w(S, \bar S)}{\min(\operatorname{vol} S, \operatorname{vol} \bar S)} , \qquad \varphi(G) = \min_S \varphi(S) , $$
burada $\operatorname{vol} S$, $S$ içindeki $d_i = \sum_j w_{ij}$ derecelerinin toplamıdır. Çizge bağlantılı olsun ve en az iki köşesi bulunsun. Çizge üzerindeki rastgele yürüyüş $i$'den $j$'ye $w_{ij}/d_i$ olasılıkla adım atar. $\pi(i) = d_i/\operatorname{vol} V$ ile tersinirdir. Demek ki $\pi(i) P(i, j) = w_{ij}/\operatorname{vol} V$'dir ve her küme için
$$ Q(S, \bar S) = \frac{w(S, \bar S)}{\operatorname{vol} V} , \qquad \frac{Q(S, \bar S)}{\min(\pi(S), \pi(\bar S))} = \varphi(S) . $$
$S$ ve $\bar S$ kümelerinden birinin kütlesi en çok yarımdır ve akış iki yönde aynıdır. Demek ki kütlesi en çok $\frac12$ olan kümeler üzerinden minimum, bütün kümeler üzerinden minimumdur ve bu yürüyüş için $\Phi_* = \varphi(G)$'dir.

Aralıklar da uyuşur. C5, normalleştirilmiş Laplasyenin ikinci özdeğeri olan $\lambda_2(L_{\mathrm{sym}})$'yi kullanır; bu Laplasyenin elemanları, @eq:mixt-symmetrized içindeki $A$ matrisi için $I - A$'nınkilerdir. Demek ki $\lambda_2(L_{\mathrm{sym}}) = 1 - \lambda_2(P) = \gamma$'dır. C5'in
$$ \tfrac12 \lambda_2(L_{\mathrm{sym}}) \le \varphi(G) \le \sqrt{2 \lambda_2(L_{\mathrm{sym}})} , $$
eşitsizliği @thm:spc-cheeger teoremidir ve bu adlarla, iletkenlik için çözülmüş olarak, @thm:mixt-cheeger teoremidir.

2 çarpanlarına dikkat etmek gerekir, çünkü bu bölüm çoğunlukla tembel yürüyüşü alır. Onun akışı da aralığı da yarısı kadardır: $\Phi_* = \frac12 \varphi(G)$ ve $\gamma = \frac12 \lambda_2(L_{\mathrm{sym}})$'dir. $\{0, 1\}^3$ küpü için C5'te $\varphi = \frac13$ ve $\lambda_2 = \frac23$, buradaki tembel yürüyüşte $\frac16$ ve $\frac13$ vardır. İki yürüyüşte de aralık iletkenliğin iki katıdır.

İki bölüm aynı eşitsizliği karşıt yönlerde kullanır.

| | C5 | bu bölüm |
| --- | --- | --- |
| verilen | veriden bir çizge | birinin çalıştırdığı bir zincir |
| istenen | iletkenliği küçük bir küme | böyle bir küme olmadığının bir ispatı ya da bir uyarı |
| küçük aralık | iyi haber: çizgenin iki grubu var | kötü haber: zincir yavaş |
| zor yarının ispatı | kesimi bir taramayla verir (@alg:spc-sweep) | aralık için bir sınır verir |

Buradaki ispat oradakinin aynısıdır. $A_u$ kümeleri, ikinci özvektörden bir eşikle okunan tarama kümeleridir. Demek ki $f_2$ özvektörü, hiçbir resim onu göstermediğinde, bir zincirin darboğazını da bulur. İki klik için $f_2$ bir klikte pozitif, ötekinde negatiftir ve $0$'daki kesim en iyi kümedir. İki tepeli hedef için $f_2$, $15$ durumunda $0$'dır ve iki yanda farklı işaretlidir.
