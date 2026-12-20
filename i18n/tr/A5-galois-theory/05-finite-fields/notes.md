---
title: Notlar
source: content/A5-galois-theory/05-finite-fields/notes.md
source_hash: "5e184596"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Galois [@galois1830], ölümünden iki yıl önce, sayılar teorisi üzerine yazdığı kısa bir makalede sonlu cisimlerden söz etti. $p$ modülünde, $\nu$ dereceli, indirgenemez bir $F(x) \equiv 0$ denkliğini aldı ve ona sanal bir $i$ kökü ekledi. Bu, gerçek sayılara $\sqrt{-1}$ eklenmesine çok benzer. $i$ cinsinden $p^\nu$ ifadeyle hesap yaptı, bunların $x^{p^\nu} = x$ denklemini sağladığını gösterdi ve içlerinden birinin ilkel kök olduğunu ileri sürdü (@exr:ffld-galois-imaginaries). $\mathbb{F}_{p^n}$ cisimlerine bu makale yüzünden hâlâ Galois cismi denir.

Moore [@moore1893], 1893'te her sonlu cismin Galois'nın cisimlerinden biri olduğunu ve her asal kuvvet için izomorfizmaya kadar bir tane bulunduğunu ispatladı (@exr:ffld-moore). Bu cisimlerle, bugün $\operatorname{PSL}_2(\mathbb{F}_q)$ diye yazılan basit grup ailesini kurarken karşılaştı. Onun $\operatorname{GF}[p^n]$ gösterimi, kodlama teorisinde $\operatorname{GF}(q)$ olarak yaşar.

Kaydırma yazmaçları sayısal elektronikle birlikte geldi. Golomb [@golomb1967], periyodu $x$'in $f$ modülündeki mertebesi olarak alarak yazmaçların dizileri üzerine standart anlatımı yazdı. Rabin [@rabin1980fields], @prop:ffld-rabin ile verilen testi ve $\mathbb{F}_q$ üzerindeki bir polinomun köklerini bulan hızlı bir olasılıksal yöntemi verdi. Daemen ve Rijmen [@daemen2002], şifreleri için $\mathbb{F}_{256}$'yı seçti, çünkü bu cisimdeki ters alma dönüşümü $\mathbb{F}_2$ üzerinde doğrusallıktan çok uzaktır. Bu şifre 2001'de AES oldu.

## Buradan nereye

Bölüm 6, Galois teorisinin temel teoremini ispatlar ve sonlu cisimler onun en temiz durumudur: $\mathbb{F}_{p^n}$'nin alt cisim kafesi, $\mathbb{Z}/n$'nin alt grup kafesinin baş aşağı çevrilmiş hâlidir (@fig:ffld-lattices). Bölüm 7, siklotomik polinomları $p$ modülünde indirger. Orada bu polinomlar $p$'nin mertebesine göre çarpanlarına ayrılır. Bölüm 10, $\mathbb{Q}$ üzerindeki Galois gruplarının elemanlarını bulmak için polinomların $p$ modülündeki çarpanlarına ayrılışını kullanır, çünkü $p$ modülündeki Frobenius dönüşümü bir devir tipi verir. Bölüm 11, $\mathbb{F}_p$'nin cebirsel kapanışını @exr:ffld-closure alıştırmasındaki gibi kurar. Sayılar teorisi ve kriptografi, ayrık logaritmanın ve $\mathbb{F}_{2^n}$'nin üzerine kurulur. Kodlama teorisi da Reed-Solomon kodlarını $\mathbb{F}_q$ üzerindeki polinomlardan kurar.

`gf` paketi, A4'teki `fpoly` paketinin üzerine kuruludur. Mathlib'de [@mathlib2026] `GaloisField p n`, $p^n$ elemanlı cisimdir. Bu cisim $x^{p^n} - x$ polinomunun parçalanma cismi olarak kurulur ve `GaloisField.card` onun büyüklüğünü verir. `FiniteField.pow_card`, $a^q = a$ eşitliğidir ve `FiniteField.roots_X_pow_card_sub_X`, @prop:ffld-roots-xq önermesidir. Teklik `FiniteField.algEquivOfCardEq` ve `GaloisField.algEquivGaloisField` ile verilir. `FiniteField.nonempty_algHom_iff_finrank_dvd`, bir sonlu cismin ancak ve ancak derecesi öbürünün derecesini böldüğünde ona gömüldüğünü söyler. Bu, @thm:ffld-subfields teoreminin özüdür. Sonlu bir taban üzerindeki Frobenius otomorfizması `FiniteField.frobeniusAlgEquivOfAlgebraic` ile verilir. $\mathbb{F}_q^\times$ grubunun devirli olması `isCyclic_subgroup_units` sonucundan çıkar ve `ZMod.card_units_eq_totient`, $\mathbb{Z}/n$'nin tersinir elemanlarını sayar.

## Başka kitaplar

[@dummitfoote2004, Kısım 14.3] aynı konuları ele alır: varlık ve teklik, alt cisimler, devirli Galois grubu ve $x^{p^n} - x$ polinomunun çarpanlarına ayrılışı. Ayrıca indirgenemez polinomların sayısını Möbius ters çevirme formülüyle verir. Lidl ve Niederreiter [@lidl1997] standart başvuru kitabıdır. Kitabın Bölüm 2'si cisimleri kurar, Bölüm 3'ü bir polinomun mertebesini ve ilkel polinomları inceler, Bölüm 8'i ise kaydırma yazmaçlarının çıktıları olan doğrusal tekrarlı dizileri işler.
