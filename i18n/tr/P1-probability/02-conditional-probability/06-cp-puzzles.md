---
title: Bilmeceler ve modelleri
source: content/P1-probability/02-conditional-probability/06-cp-puzzles.md
source_hash: "4cafbbc3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Olasılıktaki bazı bilmeceler uzun tartışmalar başlatır ve iki taraftaki insanlar da kendinden emindir. Çoğunda iki taraf, çoğu zaman bunu söylemeden, farklı modeller kullanır. Her model net bir cevap verir ve model yazıldığında tartışma biter. Bu kısım böyle üç bilmeceye bakıyor. Yöntem her seferinde aynıdır: sonuçları listeleyin, her birine hikâyeden olasılığını verin, öğrendiğimiz olayı adlandırın ve ona koşullayın.

## Üç kapı {#sec:cp-three-doors}

Bir yarışma programında üç kapalı kapı var. Birinin arkasında bir araba, ötekilerin arkasında keçiler var. Siz 1. kapıyı seçersiniz. Arabanın yerini bilen sunucu, diğer kapılardan birini açar ve bir keçi gösterir, diyelim 3. kapıyı. Sonra sunucu sorar: 2. kapıya geçmek ister misiniz? Bilmece 1975'te bir istatistik dergisine yazılan bir mektupta ortaya atıldı [@selvin1975]. Popüler bir dergi 1990'da bunu yayımlayınca binlerce okuyucu, iki kapı kaldığı ve her birinin olasılığı $1/2$ olduğu için değiştirmenin işe yaramayacağını yazdı.

Cevap sunucunun kurallarına bağlıdır, bu yüzden onları yazıyoruz. Araba her kapının arkasında $1/3$ olasılıkla bulunur. Sunucu her zaman sizin seçmediğiniz ve keçi saklayan bir kapıyı açar. Diğer iki kapının ikisinde de keçi varsa (araba 1. kapının arkasındaysa), sunucu hilesiz bir madenî parayla birini seçer. Bir sonuç bir ikilidir: arabanın kapısı $C$ ve sunucunun açtığı kapı $O$. @fig:cp-monty-hall-tree ağacı çiziyor.

::: figure fig:cp-monty-hall-tree {fig=p1-monty-hall-tree width=0.9}
Üç kapı bir ağaç olarak, 1. kapıyı seçtiğinizde. İlk düzey arabanın kapısı, ikinci düzey sunucunun açtığı kapıdır. “Sunucu 3. kapıyı açar” yapraklarının (vurgu renginde) olasılıkları $1/6$ (araba 1. kapının arkasında) ve $1/3$'tür (araba 2. kapının arkasında). Sunucunun 3. kapıyı açtığı bilindiğinde araba $2/3$ olasılıkla 2. kapının arkasındadır.
:::

::: example ex:cp-monty-hall (Üç kapı, hesaplanmış)
$O = 3$ olan sonuçlar, olasılığı $\frac{1}{3} \cdot \frac{1}{2} = \frac{1}{6}$ olan $(C, O) = (1, 3)$ ile olasılığı $\frac{1}{3} \cdot 1 = \frac{1}{3}$ olan $(2, 3)$ sonuçlarıdır; araba 2. kapının arkasındaysa sunucu 3. kapıyı açmak zorundadır. $(3, 3)$ sonucu imkânsızdır. Böylece $\mathbb{P}(O = 3) = 1/6 + 1/3 = 1/2$ olur ve şu olasılıklar bulunur:
$$\mathbb{P}(C = 2 \mid O = 3) = \frac{1/3}{1/2} = \frac{2}{3}, \qquad \mathbb{P}(C = 1 \mid O = 3) = \frac{1/6}{1/2} = \frac{1}{3}.$$
Değiştirmek $2/3$ olasılıkla kazandırır. Daha kısa bir bakış aynı cevabı verir: ilk seçiminiz $1/3$ olasılıkla doğrudur ve sunucunun hareketi bunu değiştiremez, çünkü sunucu her zaman keçili bir kapıyı açabilir. Değiştirmek ancak ve ancak ilk seçiminiz yanlışsa kazandırır.
:::

Şimdi kuralları değiştirelim. Sunucunun arabanın yerini bilmediğini ve 2. ya da 3. kapıyı her biri $1/2$ olasılıkla rastgele açtığını varsayalım. Bu sefer sunucu arabayı gösterebilirdi. Sunucunun 3. kapıyı açtığını ve bir keçi gösterdiğini varsayalım. $(1, 3)$ ve $(2, 3)$ sonuçlarının her birinin olasılığı artık $\frac{1}{3} \cdot \frac{1}{2} = \frac{1}{6}$'dır. $(3, 3)$ sonucunun olasılığı $1/6$'dır ama arabayı gösterir, bu yüzden “3. kapı keçi gösterir” olayı onu dışarıda bırakır. Gördüğümüze göre 1. ve 2. kapıların her biri arabayı $1/2$ olasılıkla saklar. Sahnedeki aynı görüntü farklı bir cevap verir, çünkü onu üreten kurallar farklıdır. Mektup yazan okuyucuların aklında bu ikinci model vardı.

## İki çocuk {#sec:cp-two-children}

Bir ailenin iki çocuğu var. Erkek (boy) için B, kız (girl) için G yazın. Çocukları $\mathrm{BB}, \mathrm{BG}, \mathrm{GB}, \mathrm{GG}$ sıralarıyla (önce büyük çocuk) modelleyin, her birinin olasılığı $1/4$ olsun. Bu, gerçek sayılara yakındır ve ikizleri göz ardı eder.

::: example ex:cp-two-children (Tek soruya üç cevap)
1. En az bir çocuğun erkek olduğunu öğreniyorsunuz. Olay $\{\mathrm{BB}, \mathrm{BG}, \mathrm{GB}\}$'dir ve $\mathbb{P}(\mathrm{BB} \mid \text{en az bir erkek}) = (1/4)/(3/4) = 1/3$.
2. Büyük çocuğun erkek olduğunu öğreniyorsunuz. Olay $\{\mathrm{BB}, \mathrm{BG}\}$'dir ve cevap $(1/4)/(1/2) = 1/2$'dir.
3. İki çocuktan rastgele seçilen biriyle tanışıyorsunuz ve bu bir erkek. Şimdi bir sonuç, bir sıra ile tanıştığınız çocuğun birlikte alınmasıdır: her birinin olasılığı $1/8$ olan sekiz sonuç. Bunların dördünde bir erkekle tanışırsınız: $\mathrm{BB}$'nin iki sonucu ile $\mathrm{BG}$ ve $\mathrm{GB}$'nin birer sonucu. Dördünden ikisi $\mathrm{BB}$'dedir, bu yüzden cevap $(2/8)/(4/8) = 1/2$'dir.
:::

Birinci ve üçüncü hikâyelerin ikisi de “ailede bir erkek var” diyor gibi görünür, ama bunlar farklı modellerde farklı olaylardır. Birincide biri iki çocuğa da baktı ve çiftle ilgili bir olguyu bildirdi. Üçüncüde siz bir çocuğu gördünüz. Bir olguyu öğrenme biçiminiz modelin parçasıdır.

## Savcının yanılgısı {#sec:cp-prosecutor}

$1\,000\,001$ yetişkinin yaşadığı bir şehirde bir suç işlenmiş ve bunlardan biri suçludur. Olay yerindeki bir iz bir şüpheliyle uyuşuyor. Bir uzman, izin kaynağı olmayan bir kişinin onunla $1/100\,000$ olasılıkla uyuştuğunu söylüyor. Savcı jüriye şöyle diyor: “Masum bir kişinin uyuşma şansı 100 000'de 1'dir, o hâlde şüphelinin masum olma şansı da 100 000'de 1'dir.” Bu, savcının yanılgısıdır [@thompson1987]. $\mathbb{P}(\text{uyuşma} \mid \text{masum})$ ile $\mathbb{P}(\text{masum} \mid \text{uyuşma})$ birbirine karıştırılır; bu, @sec:cp-conditioning kısmındaki uyarıda anlatılan hatadır.

::: example ex:cp-prosecutor (İki koşullu olasılık)
Bir model olarak, şüphelinin bütün şehirde yapılan bir aramayla bulunduğunu ve başka kanıt olmadığını varsayalım. O zaman uyuşmadan önce $1\,000\,001$ yetişkinin her biri aynı olasılıkla suçludur. Suçlu kişi uyuşur. $1\,000\,000$ masum kişiden yaklaşık $1\,000\,000/100\,000 = 10$ tanesi de uyuşur. Yani yaklaşık 11 kişi uyuşur ve yalnızca biri suçludur. Bayes kuralı bunu kesinleştirir: $N = 1\,000\,000$ masum kişi ve $q = 1/100\,000$ için şu bulunur:
$$\mathbb{P}(\text{suçlu} \mid \text{uyuşma}) = \frac{1 \cdot \frac{1}{N+1}}{1 \cdot \frac{1}{N+1} + q \cdot \frac{N}{N+1}} = \frac{1}{1 + Nq} = \frac{1}{11}.$$
Böylece $\mathbb{P}(\text{masum} \mid \text{uyuşma}) = 10/11$'dir, $1/100\,000$ değil. @fig:cp-prosecutor iki sayıyı yan yana gösteriyor.
:::

::: figure fig:cp-prosecutor {fig=p1-prosecutor width=1}
İzin iki koşullu olasılığı. (a) Bir milyon masum kişi arasında yalnızca yaklaşık 10 kişi uyuşur: $\mathbb{P}(\text{uyuşma} \mid \text{masum}) = 1/100\,000$. (b) Uyuşan 11 kişi arasında 10'u masumdur: $\mathbb{P}(\text{masum} \mid \text{uyuşma}) = 10/11$.
:::

Burada da model önemlidir. Şüpheli başka bir kanıtla, örneğin bir tanıkla bulunduysa önsel dağılım bütün şehir üzerinde düzgün değildir ve cevap değişir. Bir uyuşma güçlü bir kanıttır, ama ağırlığı başka kaç kişinin uyuşabileceğine bağlıdır. Bir mahkemenin iki sayıya da ihtiyacı vardır ve hangisini duyduğunu bilmesi gerekir.

::: pitfall
Modeli olmayan bir bilmecenin cevabı yoktur. Hesaplamadan önce sonuçları ve olasılıklarını yazın ve bilginin nasıl elde edildiğini söyleyin. İki kişi farklı cevaplar buluyorsa, aritmetiklerini karşılaştırmadan önce modellerini karşılaştırın.
:::

::: check chk:cp-puzzles
1. Bilen sunucuyla oynanan üç kapı oyununda 2. kapıyı seçiyorsunuz ve sunucu 1. kapıyı açıyor. Arabanın 3. kapının arkasında olma olasılığını bulun.
2. Bir ailenin iki çocuğu var. En az birinin kız olduğunu öğreniyorsunuz. İkisinin de kız olma olasılığını bulun.
3. @ex:cp-prosecutor içinde şehirde bunun yerine $100\,001$ yetişkin olsun. $\mathbb{P}(\text{suçlu} \mid \text{uyuşma})$ değerini bulun.
:::
