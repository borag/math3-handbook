---
title: "Notlar"
source: content/A15-finite-group-theory/08-projective-special-linear/notes.md
source_hash: "e3e9052c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Galois, $\mathrm{PSL}_2(p)$ gruplarını eliptik fonksiyonların bölünme denklemleriyle bağlantılı olarak inceledi. 29 Mayıs 1832 tarihli son mektubunda, derecesi $p + 1$ olan bir denklemin yerine derecesi $p$ olan bir denklemin yalnızca $p = 5, 7, 11$ için konabileceğini söyler [@galois1846]. Her durum için $p + 1$ noktanın ikililere bir gruplanışını verir. $p = 11$ için bunlar, @ex:pslq-eleven içindeki yirmiyüzlünün karşılıklı köşelerinin altı ikilisidir. Dickson, Galois'nın teoremi ispatsız olarak ifade ettiğini belirtir ve daha sonraki birkaç ispatı anar [@dickson1901, § 262].

Jordan, $\mathbb{F}_p$ cismi üzerindeki doğrusal grupları 1870 tarihli kitabında ele aldı [@jordan1870]. Moore 1893'te $\mathrm{PSL}_2(q)$ gruplarının basit olduğunu duyurdu ve aynı makalede sonlu cisimleri sınıflandırdı [@moore1893]. Dickson bunu bütün $n$ ve $q$ değerlerine genişletti. 1901 tarihli kitabı $\mathrm{PSL}_n(q)$'nun basitliğini, $\mathrm{PSL}_2(q)$'nun alt gruplarının listesini ve birçok izomorfizmayı içerir [@dickson1901]. Kısım 8.4'teki kısa basitlik ispatı, Iwasawa'nın 1941 tarihli bir notuna dayanır [@iwasawa1941].

Schottenfels, mertebesi 20 160 olan iki basit grubun izomorf olmadığını 1899 dolaylarında ispatladı [@schottenfels1899]. Artin, 1955 tarihli iki makalesinde o zaman bilinen basit grupların mertebelerini karşılaştırdı [@artin1955; @artin1955b]. $\mathrm{PSL}_n$ gruplarının bütün cisimler üzerindeki izomorfizmalarını ve otomorfizmalarını Schreier ve van der Waerden 1928'de buldu [@schreierwaerden1928]. Kısım 8.5'teki ayrışım, onu 1956'da Lie grupları için inceleyen Bruhat'ın adını taşır [@bruhat1956].

Bu eserlerin hepsini okumadık. Bu bölüm için yalnızca mektubu [@galois1846] ve kitabı [@dickson1901] açtık. Öteki eserler hakkında söylediklerimiz kütüphane kayıtlarına, değerlendirmelere ve başka yazarların onlar hakkında yazdıklarına dayanır.

## Buradan nereye

Bölüm 9, bir formu koruyan matris gruplarını inceler ve $A_8 \cong \mathrm{PSL}_4(2)$ olduğunu ispatlar. Bölüm 11'de $\mathrm{PSL}_3(4)$ grubu, üç Mathieu grubunun bir kuruluşunun başlangıcıdır. $\mathrm{PSL}_n(q)$ grupları da bütün sonlu basit grupların listesindeki yerlerini orada alır. G6'da, mertebesi 168 olan grup, Klein kuartiğinin simetri grubu olarak yeniden ortaya çıkar. Bu, derecesi 4 olan bir eğridir ve karmaşık noktaları üç delikli bir yüzey oluşturur. A11'de Bruhat ayrışımı, herhangi bir cisim üzerindeki cebirsel gruplar için bir araçtır ve $B$ ile $U$ alt grupları genel adlarını alır. A26, $\mathrm{GL}_n(q)$'nun karakterlerini inceler.

## Başka kitaplar

[@grove2002], bütün klasik gruplar üzerine bizim düzeyimizde bir kitaptır. [@rotman1995, Bölüm 8 ve 9], basitliği ve Mathieu gruplarıyla bağlantıyı ele alır. [@aschbacher2000, Bölüm 4 ve 7]'de transveksiyonlarıyla birlikte doğrusal gruplar, sonra da formlu uzaylar vardır. [@huppert1967, Bölüm II], Dickson'ın listesinin tam bir ispatını içerir. [@wilson2009, Bölüm 3], bütün klasik grupların yapısına genel bir bakıştır.

Mathlib, Iwasawa lemmasını `MulAction.IwasawaStructure` olarak, $1 + cE_{ij}$ matrislerini `Matrix.transvection` olarak ve en az dört elemanlı cisimler üzerinde $n = 2$ için basitliği `Matrix.ProjectiveSpecialLinearGroup.rank_two_simple` olarak içerir [@mathlib2026]. $n \ge 3$ durumunu orada bulamadık.
