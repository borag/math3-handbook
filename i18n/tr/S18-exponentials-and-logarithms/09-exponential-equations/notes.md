---
title: Notlar
source: content/S18-exponentials-and-logarithms/09-exponential-equations/notes.md
source_hash: "34aa5c02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Üstel denklemlere götüren sorular eskidir. Babil'den gelen ve bugün Louvre'da bulunan, M.Ö. 2000 ile 1700 arasına tarihlenen bir kil tablet, bileşik faizle alınan bir kredinin borcunun ne kadar sürede ikiye katlandığını soruyor gibidir. Faiz oranı tabletin üzerinde yoktur ama tarihçiler, cevaba uyduğu için oranı yılda $\%20$ kabul eder [@lewin2019]. Bugünkü yazılışla soru, $1.2^x = 2$ denklemidir. Tam cevabı $\log_{1.2} 2 \approx 3.802$ yıldır. Kâtiplerin logaritması yoktu. Tabletteki cevap 3 yıl 283 gündür, yani yaklaşık $3.787$ yıl. Tarihçilere göre kâtip cevabı önce 3 ile 4 arasında buldu, çünkü $1.2^3 = 1.728$ ve $1.2^4 = 2.0736$ olur. Sonra cevabı bu iki nokta arasındaki doğru üzerine yerleştirdi [@lewin2019]. Bu yöntem, tam cevabı için üç bin yıl daha beklemesi gereken bir soruya iyi bir değer verir.

Tam cevap logaritmayla geldi. Napier tablolarını 1614'te, Briggs onluk logaritma tablolarını 1624'te yayımladı. Bu tablolarla $x = \frac{\log 2}{\log 1.2}$ çözümü için tabloya iki kez bakmak ve bir bölme yapmak yeter. Üç yüzyıldan uzun bir süre boyunca gökbilimciler, bankacılar ve mühendisler üstel denklemleri bu yolla çözdü. Sonunda elektronik hesap makinesi tabloların yerini aldı.

## Buradan nereye

Bölüm 10, yarı ömürler ve ikiye katlanma süreleri için @thm:xeq-solve teoremini kullanır ve yarı logaritmik grafikle verilere üstel modeller uydurur. Bölüm 11, logaritmik ölçekleri inceler: desibel, pH ve deprem büyüklüğü.

$2^x = x^2$ ya da $e^x = 3x$ gibi denklemlerde hem üstel bir ifade hem de bir polinom vardır. Bu tür denklemlerin bütün çözümleri genel olarak logaritmayla yazılamaz. Çözümlerini Bölüm 4'teki gibi bir aralığı ikiye bölerek ya da N1 Analiz cildindeki daha hızlı Newton yöntemiyle buluruz. S20 Diziler ve Seriler, bir geometrik dizinin terimlerinin kaçıncı terimden sonra verilen bir sınırı geçtiğini bulmak için @thm:xeq-solve teoremini kullanır.

## Başka kitaplar

Axler [@axler2012], üstel ve logaritmik denklemleri tanım kümelerine tam dikkat ederek çözer. Simmons [@simmons1981] kısa ve açık bir anlatım verir. Rusczyk ve Crawford [@rusczyk2008], $u = b^x$ gibi değişken değiştirmelerle çözülen daha zor birçok problem içerir.
