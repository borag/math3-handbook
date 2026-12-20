---
title: FLT projesi
source: content/F4-formal-mathematics/10-large-projects/05-blue-flt.md
source_hash: "aa7c4a31"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Fermat'nın son teoremi, $n \ge 3$ olduğunda $a^n + b^n = c^n$ denkleminin pozitif tam sayılarda çözümü olmadığını söyler. Andrew Wiles teoremi 1995'te ispatladı. İspatın bir adımını Richard Taylor ile birlikte tamamladı [@wiles1995; @taylorwiles1995]. İspat, yirminci yüzyıl sayılar teorisinin büyük bir bölümünü kullanır. Biçimsel ispatı, bu bölümün en büyük projesidir.

## Plan

Kevin Buzzard projeyi Nisan 2024'te duyurdu [@buzzard2024]. Birleşik Krallık'ın araştırma kurulu EPSRC, projeyi Ekim 2024'ten Eylül 2029'a kadar beş yıl boyunca destekliyor [@flt2024]. Projenin ilk hedefi tam bir ispat değildir. Hedef, teoremi 1980'lerin sonuna kadar bilinen sonuçlara indirgemektir. Blueprint bu sonuçları ifade eder ve verilmiş kabul eder. Proje ise sonradan gelen her şeyi ispatlar [@buzzard2026]. İzlenen yol Wiles'ın yolu değildir. Khare'ye dayanan ve Taylor'ın değiştirdiği daha yeni bir yoldur.

@fig:blue-flt-plan içindeki resim planın üst kısmını gösterir. Fermat $n = 4$ durumunu, Euler $n = 3$ durumunu ispatladı. Bu yüzden bir karşı örnek, $p \ge 5$ asal üslü bir karşı örnek verir. Bu türden bir karşı örnek bir Frey paketi verir ve ondan da $Y^2 = X(X - a^p)(X + b^p)$ Frey eğrisi elde edilir. Bu eğrinin mertebesi $p$ olan noktaları, cebirsel sayıların Galois grubunun bir $\rho$ temsilini verir. Mazur'un teoremi $\rho$'nun indirgenemez olduğunu gösterir. İspatın geri kalanı $\rho$'nun indirgenebilir olduğunu gösterir. Bu çelişki teoremi ispatlar.

::: figure fig:blue-flt-plan {fig=f4-blue-flt-plan width=1.0}
FLT projesinin blueprint'inin, Bölüm 2 ve 3'ünden alınmış üst düzeyleri. Her düğümden, onu kullanan düğüme bir yay gider. Gri düğümler 1990'dan önce bilinen sonuçlardır. Mavi düğümler 1990'lar ve sonrasının matematiğini gerektirir ve projenin asıl işini taşır. Beyaz düğümler tanımlar ve kısa adımlardır. Sayılar blueprint'tekilerdir ve “ç. a. d.” çok az dallanmış demektir.
:::

Yeni matematik ikinci yarıdadır. $\rho$ gibi bir temsil *çok az dallanmış*tır: 2 ve $p$ dışındaki her asalda dallanmaz ve bu iki asalda özel bir biçimde davranır. Blueprint'in Teorem 3.4'ü, bir $\ell \ge 3$ asalı modülünde çok az dallanmış her temsilin indirgenebilir olduğunu söyler. İspatı, resmin altındaki mavi düğümler olan Teorem 3.6, 3.7 ve 3.9'u kullanır. Teorem 3.6 ve 3.7, Wiles'ın ve Taylor ile Wiles'ın yönteminin modern biçimlerini gerektirir. Bunları blueprint'in sonraki bölümleri hazırlar. Projenin işinin çoğu buradadır.

## Aralık 2026'daki durum

Proje, planının ihtiyaç duyduğu teorinin büyük bölümünü kurdu: adeller, kuaterniyon cebirleri, Hecke operatörleri ve daha fazlası. Birçok parça Mathlib'e girdi. Blueprint'te bunlar kendi başına küçük projeler olarak görünür.

Eylül 2026'da farklı bir biçimsel ispat ortaya çıktı. Anthropic şirketinin bir yapay zekâ modeli, Fermat'nın son teoreminin tam bir ispatını Lean'de on bir günde üretmişti [@buzzard2026b]. Bu ispat, Darmon, Diamond ve Taylor'ın 1995'te anlattığı biçimiyle Wiles'ın ve Taylor ile Wiles'ın daha eski yolunu izler. 13 milyondan fazla satırı vardır ve derlenmesi Mathlib'inkinin neredeyse yirmi katı sürer. Buzzard onu derledi ve kontrol etti.

Bu ispat FLT projesini sona erdirmez. Projenin, bir ispatın karşılamadığı iki amacı hâlâ vardır. Biri, modern sayılar teorisinin ana nesnelerini başkalarının kullanabileceği bir biçimde Mathlib'e eklemektir. Öbürü, insanların modern ispatı düğüm düğüm inceleyebileceği bir belgedir. Kimsenin okumadığı 13 milyon satırlık bir ispat kontrol edilmiştir ama açıklamaz. Projenin blueprint'i insanlar için yazılmıştır.

::: check chk:blue-flt
1. Plan neden yalnızca $p \ge 5$ asal üslerine ihtiyaç duyar?
2. Bir teoremi 1980'lerin sonuçlarına indirgemek ne demektir? @fig:blue-flt-plan içindeki hangi düğümler verilmiş kabul edilir?
3. Tam bir biçimsel ispatın karşılamadığı bir FLT projesi hedefini söyleyin.
:::
