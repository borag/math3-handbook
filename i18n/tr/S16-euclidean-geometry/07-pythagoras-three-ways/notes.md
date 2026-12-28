---
title: Notlar
source: content/S16-euclidean-geometry/07-pythagoras-three-ways/notes.md
source_hash: "47654c72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$a^2 + b^2 = c^2$ bağıntısı Pisagor'dan çok daha eskidir. Irak'ın güneyindeki Larsa kentinden gelen, bugün Plimpton 322 diye adlandırılan ve MÖ 1800 civarında yazılan bir kil tablet, dik üçgenlere ait on beş satırlık sayı listesi verir [@robson2002]. İlk satırı 119 ve 169 sayılarını verir ve $119^2 + 120^2 = 169^2$ olur. Eski Babil'e ait başka tabletler, bir karenin köşegenini kenarından, bir dikdörtgenin bir kenarını diğer kenarından ve köşegeninden bulur [@oconnor2000py]. Yazıcıların bir ispatı olup olmadığını bilmiyoruz. Tabletler kuralları ve çözülmüş problemleri gösterir, ispatları göstermez.

Pisagor, MÖ altıncı yüzyılda Sisam Adası'nda ve güney İtalya'da yaşadı [@oconnor1999pt]. Sonraki Yunan yazarlar bağıntıyı ona mal eder ve Proklos, teoremi bulduğunda bir öküz kurban ettiği hikâyesini aktarır [@heath1908]. Pisagor'dan hiçbir yazı günümüze ulaşmamıştır ve varsa hangi ispatı bulduğunu kimse bilmez. Elimizdeki ilk ispat Öklid'indir: MÖ 300 civarında yazılan *Elemanlar*'ın I. Kitabının 47. önermesi. I. Kitabın son önermesi olan 48. önerme, teoremin karşıtıdır [@heath1908]. Öklid, VI. Kitabın 31. önermesinde benzer şekillerle ikinci bir ispat verir. Bu ispat, @sec:pyt-similar içindeki ispatımıza yakındır ve üç kenar üzerindeki yalnızca kareler değil, herhangi benzer şekillerin de aynı bağıntıyı sağladığını gösterir.

Çin metinleri teoreme *gougu* kuralı der [@oconnor2003nc]. Bir kare içinde dört üçgenden oluşan, @fig:pyt-garfield (b) içindeki resme yakın bir çizim, *Zhoubi suanjing* üzerine yazılan yorumlarda görülür [@oconnor2003tc; @joyce1996i47]. Hindistan'da, on ikinci yüzyılda yaşayan II. Bhaskara'nın, @exr:pyt-bhaskara içindeki şekli çizip ispat olarak yalnızca “Bakın” sözcüğünü yazdığı söylenir. Loomis bunu bir hikâye olarak anlatır [@loomis1940].

James A. Garfield, ispatını 1876'da, Kongre üyesiyken *New England Journal of Education* dergisinde yayımladı. Elisha S. Loomis'in *The Pythagorean Proposition* adlı kitabının 1940 tarihli ikinci basımı, teoremin 370 ispatını yöntemlerine göre sıralayarak bir araya getirir [@loomis1940]. O günden bu yana çok daha fazlası bulunmuştur.

## Buradan nereye

Bölüm 8 teoremi bir çemberin kirişleri ve teğetleri için kullanır. Bölüm 10, bu bölümdeki alan ispatlarına sağlam bir temel vererek geri döner. Bölüm 12, analitik ispatlar için @eq:pyt-distance uzaklık formülünü kullanır. Bu formülle, iki doğrunun dik olma koşulu eğimlerine ilişkin bir koşula dönüşür.

S19'da @thm:pyt-acute-obtuse içindeki formüller, her üçgen için geçerli olan ve $\cos 90^\circ = 0$ durumu olarak Pisagor bağıntısını içeren $c^2 = a^2 + b^2 - 2ab\cos C$ kosinüs teoremine dönüşür. S23'te, herhangi bir boyutlu uzayda $(x_1, x_2, \ldots, x_n)$ vektörünün uzunluğu, @prop:pyt-box izlenerek $\sqrt{x_1^2 + x_2^2 + \cdots + x_n^2}$ ile tanımlanır. Sayı teorisinde, $n \ge 3$ için $x^n + y^n = z^n$ denkleminin pozitif tam sayılarda çözümü olup olmadığı sorusu, Fermat'nın son teoreminin konusudur. Andrew Wiles 1994'te çözüm olmadığını ispatladı [@wiles1995].

## Başka kitaplar

Kiselev [@kiselev2006], teoremi @sec:pyt-similar içindeki gibi benzer üçgenlerle ispatlar. Jacobs [@jacobs2003], koordinatlarla çok sayıda uygulama ve alıştırma içerir. Hadamard [@hadamard2008], @thm:pyt-altitude ve @thm:pyt-acute-obtuse içindeki bağıntıları birlikte verir ve bir üçgendeki uzunluklar üzerine daha zor alıştırmalar ekler.
