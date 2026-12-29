---
title: "Hazır mısınız?"
source: content/F8-model-theory/00-front/02-f8-are-you-ready.md
source_hash: "877c4ba1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın F2 Mantık, F3 Kümeler Teorisi ve A5 Galois Teorisi ciltlerinden kullandığı becerileri sınar. Testte 15 soru vardır. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişinin yaklaşık 60 dakikaya ihtiyacı olur. Cevaplar kitabın sonunda, @sec:f8-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 veya daha fazla doğru cevabınız varsa Bölüm 1 ile başlayın. Bir soruyu yapamazsanız, bu kitabın o soruyu gerektiren bölümüne gelmeden önce, sorunun cevabında adı verilen kısmı okuyun. Soru 1, 2, 4, 5, 6, 9 ve 14 Bölüm 1 için, Soru 3 ise Bölüm 2 için gereklidir. Soru 8, 11 ve 13 Bölüm 3 için, Soru 7 Bölüm 4 için, Soru 12 ise Bölüm 5 için gereklidir. Soru 15 Bölüm 6 için, Soru 10 ise Bölüm 7 için gereklidir.

## Formüller, modeller ve teoriler

1. $\exists y \, (x < y \wedge \forall x \, \neg (y < x))$ formülüne bakın. $x$'in hangi bulunuşları serbesttir? Formül, $(\{0, 1, 2, 3\}, <)$ sıralamasında $x$'in hangi değerleri için, $(\mathbb{N}, <)$ içinde hangi değerleri için doğrudur?
2. $(\mathbb{Q}, <)$ içinde doğru, onun $(\mathbb{Z}, <)$ alt yapısında yanlış olan bir cümle bulun. $\psi$ niceleyicisiz bir formül olsun ve $\forall x \, \forall y \, \psi(x, y)$ bir yapıda doğru olsun. Neden her alt yapıda doğrudur?
3. $T$, $(\mathbb{N}, 0, S, +, \cdot, <)$ içinde doğru olan bütün cümlelerin kümesi olsun. $T$'nin, modelin $0, S0, SS0, \dots$ elemanlarının her birinden büyük bir elemanı olan bir modeli olduğunu gösterin.
4. $\{1, 2, 3, \dots\}$ kümesi, sıralamasıyla, $(\mathbb{N}, <)$'nin bir alt yapısıdır ve iki sıralama izomorftur. Elemanter bir alt yapı mıdır? $(\mathbb{Z}, <)$, $(\mathbb{R}, <)$'nin elemanter bir alt yapısı mıdır?
5. $(K, 0, 1, +, \cdot, <)$ ile $(\mathbb{R}, 0, 1, +, \cdot, <)$ içinde aynı cümlelerin doğru olduğu sayılabilir bir $K$ gerçek sayılar kümesi neden vardır? $K$ elemanter bir alt yapının evreniyse $\sqrt{2}$, $\sqrt[3]{5}$ ve $1/7$ sayılarından hangileri $K$ içinde olmak zorundadır?
6. Bir teorinin tam olması ne demektir? Uç noktasız yoğun doğrusal sıralamaların $\mathrm{DLO}$ teorisinin, izomorfizma farkıyla, tam olarak bir sayılabilir modeli vardır. Buradan $\mathrm{DLO}$'nun tam olduğu neden çıkar?
7. $\mathrm{DLO}$'da $\exists x \, (a < x \wedge x < b \wedge \neg (x = c))$ formülüne denk olan niceleyicisiz bir formül bulun. Yalnızca 0 parametresini kullanan bir formül, $(\mathbb{Q}, <)$ içinde $\mathbb{Q}$'nun hangi alt kümelerini tanımlayabilir? Bunlar kaç tanedir?
8. $n \ge 1$ için $\mathfrak{A}_n$, $(\{1, 2, \dots, n\}, <)$ sıralaması ve $U$, $\{1, 2, 3, \dots\}$ üzerinde esas olmayan bir ultrafiltre olsun. $\mathfrak{A}_n$'lerin ultraçarpımının en küçük ve en büyük elemanı var mıdır? Sonlu mudur? Yoğun bir sıralama mıdır?

## Kardinaller, Zorn lemması ve ultrafiltreler

9. $\kappa$ sonsuz bir kardinal olsun. Büyüklüğü $\kappa$ olan bir kümenin kaç sonlu alt kümesi vardır? Her birinin büyüklüğü $\aleph_1$ olan $\aleph_0$ kümenin birleşiminin büyüklüğü nedir? $(2^{\aleph_0})^{\aleph_0}$ nedir?
10. Sayılabilir ordinallerin sayılabilir bir kümesinin sayılabilir bir üst sınırı olduğunu ispatlayın. Bu, $\omega_1$'in kofinalitesi hakkında ne söyler? $\aleph_\omega$'nın kofinalitesi nedir?
11. $\mathcal{X}$, $\mathbb{N}$'nin, tümleyeni sonlu olan bütün alt kümelerinin kümesi olsun. $\mathbb{N}$ üzerinde $\mathcal{X}$'i içeren bir ultrafiltre neden vardır? Bu ultrafiltre sonlu bir küme içerebilir mi?

## Cisimler

12. $\sqrt{2} + \sqrt{3}$ kökü olan, rasyonel katsayılı, derecesi 4 olan bir polinom bulun. $\mathbb{Q}(\sqrt{2}, \sqrt{3})$'ün $\mathbb{Q}$ üzerindeki derecesi nedir? Daha büyük hiçbir cismin $\mathbb{C}$'nin cebirsel bir genişlemesi olmamasının bir nedenini verin.
13. 64 elemanlı cismin alt cisimleri hangi sonlu cisimlerdir? 4 elemanlı cisim, 8 elemanlı cismin bir alt cismi midir? $\mathbb{F}_p$'nin bir cebirsel kapanışının her elemanı sonlu bir cismin içinde midir?
14. $\mathbb{C}$'nin $\mathbb{Q}$ üzerindeki bir aşkınlık tabanı nedir ve büyüklüğü nedir? İki cebirsel kapalı cismin karakteristiği 0, büyüklüğü $\mathbb{R}$'nin büyüklüğüdür. Bunlar neden izomorftur? İzomorfizma farkıyla, karakteristiği 0 olan kaç sayılabilir cebirsel kapalı cisim vardır?
15. $K = \mathbb{Q}(\sqrt{2}, i)$ olsun. $K$'nin dört otomorfizmasını betimleyin. $\sqrt{2}$'yi $-\sqrt{2}$'ye ve $i$'yi $-i$'ye gönderen otomorfizma $K$'nin hangi elemanlarını sabit bırakır? Galois teorisinin hangi teoremi $\mathbb{Q}$ ile $K$ arasındaki cisimleri bir grubun alt gruplarıyla sayar?
