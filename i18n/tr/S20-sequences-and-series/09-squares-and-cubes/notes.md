---
title: Notlar
source: content/S20-sequences-and-series/09-squares-and-cubes/notes.md
source_hash: "21bd1444"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Arşimet Siraküza'da yaşadı ve MÖ 212'de şehir yağmalanırken öldü [@heath1897, Giriş, Bölüm I]. Spiraller Üzerine adlı kitabında, eşit adımlarla büyüyen $a, 2a, 3a, \dots, na$ doğru parçaları hakkında bir lemma ispatlar. Bizim sözlerimizle bu lemma $(n + 1)n^2a^2 + a(a + 2a + \dots + na) = 3\left(a^2 + (2a)^2 + \dots + (na)^2\right)$ der. Heath, bunun @thm:sqc-squares teoremindeki formül olduğunu gösterir [@heath1897, s. 107-109]. Arşimet bu lemmayı, @prop:sqc-bounds önermesindekilere benzer sınırlarla birlikte, bir spiralin alanını ve cisimlerin hacimlerini bulmak için kullandı [@heath1897, s. 162].

Gerasalı Nikomakhos MS 100 dolaylarında yaşadı [@heath1921v1, s. 97]. Aritmetiğe Giriş adlı kitabında tek sayıları @fig:sqc-nicomachus içindeki resimdeki gibi satırlar hâlinde yazdı ve satırların toplamlarının 1, 8, 27, 64 gibi küpler olduğunu gördü [@heath1921v1, s. 108]. Heath, Nikomakhos'un küplerin toplamı için bir formül söylemediğini belirtir. Onuncu ve on birinci yüzyıllarda yaşayan Arap cebirci el-Kerecî, bu formülü @fig:sqc-gnomon-square içindeki gibi L biçimli parçalara bölünmüş bir kareyle ispatladı [@heath1921v1, s. 109-110].

Hindistan'da Aryabhata'nın Aryabhatiya adlı eseri MS 499 dolaylarına aittir [@clark1930, s. 55]. Eserin dizelerinden biri, tabanı üçgen olan bir yığındaki top sayısını verir: $\frac{n(n + 1)(n + 2)}{6}$. Sonraki dize, karelerin toplamını $\frac{n(n + 1)(2n + 1)}{6}$ olarak, küplerin toplamını da sayıların toplamının karesi olarak verir [@clark1930, s. 37-38].

Gülle yığınları İngiltere'de yeniden karşımıza çıkar. Walter Raleigh, Thomas Harriot'tan top güllelerinin istiflenmesiyle ilgili problemleri çözmesini istedi. Harriot'un 12 Aralık 1591 tarihli bir el yazmasında cevaplarını içeren bir tablo vardır. Raleigh, top güllelerinden oluşan bir piramitteki gülle sayısını da sordu [@oconnor2000b].

Édouard Lucas 1875'te, kare olan bütün kare piramit sayılarını sordu. Bunlar yalnızca $P_1 = 1$ ve $P_{24} = 4900$ sayılarıdır. G. N. Watson ilk eksiksiz ispatı 1918'de verdi [@pletser2014]. W. S. Anglin 1990'da daha kısa bir ispat verdi [@anglin1990].

## Başka kitaplar

Graham, Knuth ve Patashnik karelerin toplamını birçok yolla bulur ve yöntemleri karşılaştırır [@graham1994, Kısım 2.5]. Gelfand ve Shen [@gelfand1993] ile Rusczyk ve Crawford [@rusczyk2008], bu kitabın düzeyinde kuvvetlerin toplamı üzerine daha fazla problem içerir. Lean ispat yardımcısının Mathlib kütüphanesinde `Finset.sum_range_pow` teoremi, Bernoulli sayılarıyla her $p$ için $p$. kuvvetlerin toplamını verir [@mathlib2026].

## Buradan nereye

Bölüm 10, bir toplamın terim sayısının sonsuza kadar sürmesine izin verir. N1 Analiz'de @fig:sqc-volume içindeki sütunlar gittikçe incelir ve $y = x^2$ eğrisinin altında 0'dan $a$'ya kadar olan alan, $\frac{a^3}{3}$ integraline dönüşür. Bu, $n$ büyüdükçe $\frac{P_n}{n^3}$ sayılarının $\frac13$'e yaklaşmasının başka bir ifadesidir. S21 Sayma ve Olasılık, $n$ nesne arasından 2 ve 3 nesne seçmenin yollarını sayar ve $T_n$ ile $\mathrm{Te}_n$ sayıları bu tür sayımlar olarak geri gelir. S22 İstatistik'te @exr:sqc-spread içindeki toplam, $1, 2, \dots, n$ verisinin yayılımını verir. D1 Ayrık Matematik ve F1 İspatlar, her kuvvetin toplamını farklar hesabıyla ve Bernoulli sayılarıyla bulur.
