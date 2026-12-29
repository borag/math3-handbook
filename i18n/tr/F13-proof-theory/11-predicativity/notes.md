---
title: "Notlar"
source: content/F13-proof-theory/11-predicativity/notes.md
source_hash: "2b450b09"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

O. Veblen fonksiyonlarını 1908'de ortaya koydu [@veblen1908]. “Yüklemsel” sözcüğü, B. Russell ile H. Poincaré arasında 1905'ten sonra geçen tartışmadan gelir. H. Weyl 1918'de analizin bir bölümünü bu temel üzerine kurdu [@weyl1918a]. G. Kreisel 1958'de, dallandırılmış bir sistemin yalnızca önceden gerekçelendirilmiş düzeylerde kullanılmasını önerdi. S. Feferman 1964'te [@feferman1964], K. Schütte 1965'te [@schutte1965], her biri kendi başına, $\Gamma_0$ limitini yayımladı. Birincisi dışında bu olgular için kaynağımız Feferman'ın derleme makalesidir [@feferman2005].

@thm:pdic-girard-hirst, J.-Y. Girard'a aittir ve onun 1987 tarihli kitabındadır [@girard1987]. J. Hirst doğrudan bir ispat verdi [@hirst1994], A. Marcone ile A. Montalbán bu ispatı biraz değiştirdi [@marcone2011]. Bizim ispatımız onlarınkinin bir varyantıdır. Onların kullandığı Turing sıçraması biçiminin yerine görüntü kümesinin bir listesini kullanır. Alıştırmalarımızın en zoru olan @exr:pdic-epsilon-numbers, ulaşılabilir ordinallere kendine özgü bir yoldan gider.

J. Kruskal teoremini 1960'ta ispatladı [@kruskal1960]. En küçük bir kötü diziyle yapılan ispat C. Nash-Williams'a aittir [@nashwilliams1963]. $\Gamma_0$ ile bağlantıyı H. Friedman gördü. Friedman'ın bu sonuçları S. Simpson'ın bir makalesindedir [@simpson1985]. $h$ fonksiyonu özen ister. J. Gallier, daha önceki iki tanımın monoton olmadığını buldu. Bunu 8. kısmının sonunda ve 9. kısmında söyler ve Simpson'ın soruna kendisinin de dikkat çekmiş olduğunu ekler [@gallier1991]. Tablomuz onun onarılmış tanımıdır ve @sec:pdic-kruskal kısmında tam bir ispat vardır.

*Neleri okuduk.* Marcone ile Montalbán'ın makalesinin 1-4. kısımlarını arXiv'deki kopyasından okuduk. Gallier'nin makalesini, Feferman'ın derleme makalesini ve Weaver'ın ön baskısını da özgün metinlerinden okuduk. Gallier'nin ve Feferman'ın makalelerini, yazarların sayfalarındaki kopyalardan okuduk. Gallier'nin makalesinin 1997 tarihli bir düzeltmesi vardır, onu açamadık. Rathjen ile Sieg'in derleme makalesinin 5.2 numaralı kısmını okuduk [@rathjensieg2024]. Feferman'ın 1964 tarihli çalışmasını, Schütte'nin [@schutte1965; @schutte1977] ve Pohlers'in çalışmalarını açamadık. Onlar hakkında söylediklerimiz derleme makalelerini izler. Onlardan gönderme yaptığımız tek yer olan, Schütte'nin kitabının VIII. bölümü, Feferman'ın derleme makalesinden alınmıştır. Öbür bütün çalışmalar için yalnızca kaynakça bilgilerini kontrol ettik. @thm:pdic-well-ordering-principles, @thm:pdic-gamma-lower ve @thm:pdic-atr ispatsız ifade edilmiştir.

## Başka gelenekler

Birçok yazar $\varphi \alpha \beta$ ya da $\varphi(\alpha, \beta)$ yazar. Bazıları sabit noktalarla başlar, dolayısıyla onların $\varphi_0(\beta)$'sı bizim $\varepsilon_{\beta}$'mızdır. Bazı kitaplarda $\mathsf{RA}_{\alpha}$'nın $\alpha$'ya kadar (kendisi de içinde) düzeyleri vardır, başkalarında ise $\alpha$'nın altındaki düzeyleri vardır. @def:pdic-reachable bu kitap için yapılmıştır. Birçok yazar bir düğümün çocuklarına, bir gömmenin koruması gereken bir sıra verir. Kruskal teoreminin bu biçimi daha güçlüdür. İspatımız onu da verir, çünkü Higman lemması harflerin sırasını korur.

## Buradan nereye

Bölüm 12, yüklemsel olmayan tanımlarla $\Gamma_0$'ın üstüne çıkar. Planlanan F20 cildi tersine matematik üzerinedir.

## Başka kitaplar

W. Pohlers'in [@pohlers2009] ve K. Schütte'nin [@schutte1977] kitaplarında yüklemsel sistemlerin çözümlemesi eksiksiz olarak vardır. Gallier'nin makalesi, sonlu ağaçlara ve $\Gamma_0$'a iyi bir giriştir. Kruskal teoreminin tam gücü için M. Rathjen ile A. Weiermann'ın makalesine bakın [@rathjenweiermann1993]. Bu iki kitabı ve bu makaleyi okumadık.
