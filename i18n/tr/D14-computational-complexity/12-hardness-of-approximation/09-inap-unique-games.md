---
title: Tek çözümlü oyunlar
source: content/D14-computational-complexity/12-hardness-of-approximation/09-inap-unique-games.md
source_hash: "f498d04a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde MAX-CUT için bir algoritmadan gelen $0.878\dots$ oranı ve Håstad teoreminden gelen $0.941\dots$ sınırı vardır. İkisinden hangisi iyileştirilebilir? 2002'de Khot, etiket örtüsü hakkında bunu karara bağlayacak bir soru sordu [@khot2002].

## Sanı

Bir etiket örtüsü örneğinde $u$'nun etiketi $v$'nin etiketini belirler, ama bunun tersi olmaz. @prop:inap-label-gap içinde bir tümcenin birkaç ataması bir değişkene aynı değeri verir. Şimdi her etiketin öbürünü belirlemesini istiyoruz.

::: definition def:inap-unique-games (Tek çözümlü oyun, tek çözümlü oyunlar sanısı) {lean="none: a conjecture on reductions that are not in this library"}
$k$ etiketli bir *tek çözümlü oyun*, $|\Sigma_U| = |\Sigma_V| = k$ olan ve her $\pi_e$ fonksiyonunun birebir örten olduğu bir etiket örtüsü örneğidir.

Şu önermeye **tek çözümlü oyunlar sanısı** (unique games conjecture) denir: $\varepsilon + \delta < 1$ olan bütün $\varepsilon > 0$ ve $\delta > 0$ için öyle bir $k$ sayısı vardır ki, $k$ etiketli ve $\mathrm{val}(\Gamma) \geq 1 - \varepsilon$ olan tek çözümlü $\Gamma$ oyunlarını $\mathrm{val}(\Gamma) \leq \delta$ olanlardan ayırt etmek $\mathrm{NP}$-zordur.
:::

Kutunun ikinci kısmı bir teorem değil, bir sanıdır. Bu kitap onu ispatlamaz ve ona gerek duyan her sonuç bunu söyler.

@ex:inap-label-cover içindeki ikinci oyun, iki etiketli ve değeri $\frac34$ olan bir tek çözümlü oyundur. Daha geniş bir aile, iki değişkenli doğrusal denklemlerdir: $(u, v)$ ayrıtı, her ayrıt için bir $c$ sayısıyla, $k$ modülüne göre $\ell(v) = \ell(u) + c$ ister.

$\mathrm{P} \neq \mathrm{NP}$ ise $1 - \varepsilon$ sayısının yerine $1$ konamaz. Tek çözümlü bir oyunun bütün ayrıtları sağlayan bir etiketlemesi varsa onu polinom zamanda buluruz: her bağlantılı parçada bir etiket bütün öbürlerini belirler (@exr:inap-unique-perfect). Sanıda birkaç ayrıt yanlıştır ve hangilerinin yanlış olduğunu kimse söylemez.

::: theorem thm:inap-kkmo (Khot, Kindler, Mossel ve O'Donnell) {lean="none: a theorem that is stated without proof, and it needs a conjecture"}
Tek çözümlü oyunlar sanısı doğruysa, her $\varepsilon > 0$ için MAX-CUT'a $\alpha + \varepsilon$ oranında yaklaşmak $\mathrm{NP}$-zordur. Burada $\alpha = 0.878567\dots$, @thm:inap-goemans-williamson içindeki sabittir.
:::

Bunu ispatsız ifade ediyoruz [@khotkindlermosselodonnell2007]. $\alpha$ sayısı geometrik bir problemden ve bir algoritmadan gelir. Sanı altında sınır odur: rastgele bitli algoritma her $\varepsilon \in (0, \frac12)$ rasyonel sayısı için ortalama $\alpha - \varepsilon$'a ulaşır ve $\alpha + \varepsilon$ $\mathrm{NP}$-zordur. İspat, bir etiketi $2^k$ bitlik bir kelime olarak yazar ve onu iki bitle test eder. Mossel, O'Donnell ve Oleszkiewicz'in “çoğunluk en kararlıdır” teoremini kullanır: çok sayıda bitin, iki değeri de eşit sıklıkta alan ve her bitin etkisinin az olduğu fonksiyonlarını alın. Bunlar arasında gürültüye en az duyarlı olan, etkilerle birlikte $0$'a yakınsayan bir hata farkıyla, çoğunluktur.

## İki etikete karşı iki etiket

Sanının daha zayıf bir biçimi bir teoremdir. Bir *2'ye 2 oyunda* iki alfabenin de $2k$ etiketi vardır. Her $e = (u, v)$ ayrıtı için $u$'nun etiketleri $k$ çifte, $v$'nin etiketleri $k$ çifte ayrılır ve iki çift listesi arasında birebir örten bir eşleme verilir. $\ell(u)$'nun çifti $\ell(v)$'nin çiftine gönderiliyorsa bir etiketleme $e$'yi sağlar.

::: theorem thm:inap-two-to-two (2'ye 2 oyunlar) {lean="none: a theorem of Khot, Minzer and Safra that is stated without proof"}
$\varepsilon + \delta < 1$ olan bütün $\varepsilon > 0$ ve $\delta > 0$ için şu özelliği olan bir $k$ sayısı vardır. $2k$ etiketli ve değeri en az $1 - \varepsilon$ olan 2'ye 2 oyunları, değeri en çok $\delta$ olanlardan ayırt etmek $\mathrm{NP}$-zordur.
:::

İspatı Khot, Minzer ve Safra tamamladı [@khotminzersafra2023]. Teoremi ispatsız ifade ediyoruz. Teorem, ayrıtlarının yaklaşık yarısı sağlanabilen tek çözümlü oyunlar için bir aralık verir.

::: corollary cor:inap-half-unique (Ayrıtların yarısıyla tek çözümlü oyunlar) {lean="none: rests on a theorem of Khot, Minzer and Safra that is stated without proof"}
2'ye 2 oyunlar hakkındaki teorem (@thm:inap-two-to-two) gereğince şu geçerlidir. $\varepsilon + \delta < 1$ olan bütün $\varepsilon > 0$ ve $\delta > 0$ için şu özelliği olan bir $k$ sayısı vardır. $k$ etiketli ve değeri en az $\frac{1 - \varepsilon}{2}$ olan tek çözümlü oyunları, değeri en çok $\frac{\delta}{2}$ olanlardan ayırt etmek $\mathrm{NP}$-zordur.
:::

::: proof
Bir 2'ye 2 oyunun her $e$ ayrıtının yerine, birebir örten fonksiyonları olan iki paralel ayrıt koyun. $e$, $\{a, a'\}$ çiftini $\{b, b'\}$ çiftine gönderiyorsa birinci ayrıtta $a \mapsto b$, $a' \mapsto b'$, ikincisinde $a \mapsto b'$, $a' \mapsto b$ olur. $e$'yi sağlayan bir etiketleme iki yeni ayrıttan tam olarak birini sağlar. $e$'yi ihlal eden bir etiketleme ikisini de ihlal eder. Demek ki her etiketleme eski oranın tam yarısını sağlar ve değer $2$'ye bölünür.
:::

Tek çözümlü oyunlar sanısı, $\frac{1 - \varepsilon}{2}$ yerine $1 - \varepsilon$ değerini ister. Bu sonuç bunu vermez.

## Yazıldığı gün bilinenler

Bu, 27 Aralık 2026'daki durumdur, bu kitabın kontrol ettiği kadarıyla. Yukarıdaki teoremler yayımlanmış ve hakem incelemesinden geçmiştir. Tek çözümlü oyunlar sanısının kendisi için hakem incelemesinden geçmiş hiçbir ispat bilmiyoruz. 23 Eylül 2026 tarihli bir ön baskı, $\mathrm{3SAT}$'tan bir indirgemeyle bir ispat iddia ediyor [@openai2026av]. Aynı tarihli ikinci bir ön baskı, sağdaki her etiketin soldaki tam olarak iki etiketten geldiği oyunlar için $1$'e karşı $\delta$ aralığı iddia ediyor [@openai2026aw]. O tarihli iki ön baskı daha, sanı olmadan $\mathrm{NP}$-zorluk iddia ediyor: MAX-CUT için $\alpha$'nın üzerindeki her sabit oranda [@openai2026ay] ve köşe örtüsü için $2$'nin altındaki her sabit oranda [@openai2026az]. 24 Eylül 2026 tarihli beşincisi $n$ köşeli çizgeler hakkındadır. $0 < \delta < \frac13$ olan her $\delta$ için iki grubu ayırt etmenin $\mathrm{NP}$-zor olduğunu iddia ediyor: uygun bir $3$-boyaması olan çizgeler ve $\delta n$ köşeli bağımsız kümesi olmayan çizgeler [@openai2026ax]. Fei, Minzer ve Wang'ın Ekim 2026 tarihli bir ön baskısı, sağdaki her etiketin soldaki tam olarak dört etiketten geldiği oyunlar hakkındadır. Her $\varepsilon > 0$ için $1$'e karşı $\varepsilon$ aralığı iddia ediyor [@feiminzerwang2026]. Bu altısının hakem incelemesinden geçmiş bir sürümünü bulamadık. Bu kitapta sanı bir sanı olarak kalır ve hiçbir ispat bu iddialara dayanmaz.

::: check chk:inap-unique-games
1. Şu etiket örtüsü örneklerinden hangileri tek çözümlü oyundur: @ex:inap-label-cover içindeki birinci oyun, oradaki ikinci oyun, @prop:inap-label-gap içindeki örnekler?
2. @thm:inap-kkmo neden $\mathrm{P} \neq \mathrm{NP}$ ise MAX-CUT'a $0.9$ oranında yaklaşılamayacağını söylemez?
3. $k$ etiketli her tek çözümlü oyunun değerinin en az $\frac1k$ olduğunu gösterin.
:::
