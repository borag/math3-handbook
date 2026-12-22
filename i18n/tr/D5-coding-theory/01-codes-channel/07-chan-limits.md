---
title: "İyi bir kodun neye ihtiyacı var?"
source: content/D5-coding-theory/01-codes-channel/07-chan-limits.md
source_hash: "58382df7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İyi bir kodun yüksek bir oranı, büyük bir en küçük uzaklığı ve hızlı bir çözücüsü vardır ve bu istekler birbiriyle çatışır. Tablo, karşılaştığımız kodları listeler.

| Kod | $(n, M, d)$ | oran $R$ | göreli uzaklık $\delta$ |
|:--|:--|:--|:--|
| uzunluğu 3 olan parite kodu | $(3, 4, 2)$ | $0.67$ | $0.67$ |
| uzunluğu $n$ olan tekrar kodu | $(n, 2, n)$ | $1/n$ | $1$ |
| aramayla bulunan, uzunluğu 6 olan kod | $(6, 8, 3)$ | $0.5$ | $0.5$ |
| A1'in Hamming kodu | $(7, 16, 3)$ | $0.57$ | $0.43$ |
| uzunluğu $2^r - 1$ olan Hamming kodu | $(2^r - 1, 2^{n - r}, 3)$ | $1 - r/n$ | $3/n$ |

Her aile bir istekten vazgeçer. Tekrar kodları $\delta = 1$'i korur, ama oranları 0'a yakınsar. Hamming kodlarının oranı 1'e yakındır ve hızlı bir çözücüleri vardır, ama $\delta \to 0$ olur (@ex:chan-hamming-family). @thm:chan-shannon-bsc teoremindeki rastgele kodlar için bildiğimiz hızlı bir çözücü yoktur.

## Oran ve uzaklık düzlemi

Her kodu birim karenin $(\delta, R)$ noktası olarak çizin. Yeterince büyük her uzunluktaki kodlar hangi noktalara ulaşabilir? Bölüm 4 bunu kısmen yanıtlar. Singleton sınırı gereğince, uzunluğu $n$ olan hiçbir kod $R = 1 - \delta + 1/n$ doğrusunun yukarısında değildir, dolayısıyla uzun kodlar en iyi durumda $R = 1 - \delta$ doğrusuna yaklaşır. @ex:chan-no-six örneğindeki ayrık yuvarların sayımı, @thm:chan-ball-entropy gereğince, uzun ikili kodlar için $R \le 1 - h(\delta/2)$ Hamming sınırı olur. Öteki yönde, kod kelimelerinin açgözlü bir seçimi her $\delta < 1/2$ için $R \ge 1 - h(\delta)$'ya ulaşır; bu, Gilbert ve Varshamov'un sınırıdır. En iyi eğri bu sınırların arasında bir yerdedir ve nerede olduğunu kimse bilmez.

Düzlem, bir hasmın seçtiği hatalar ile rastlantının seçtiği hataları da birbirinden ayırır. $pn$ hatanın her örüntüsünü düzeltmek için bir kodun $d \ge 2pn + 1$ koşuluna, dolayısıyla $\delta > 2p$ koşuluna ihtiyacı vardır. O zaman Hamming sınırı onun oranına yaklaşık $1 - h(p)$'lik bir tavan koyar ve Bölüm 4'ün sınırları bu tavanı daha da indirir. Rastgele hatalar daha yumuşaktır: @thm:chan-shannon-bsc $1 - h(p)$'nin altındaki her orana ulaşır, çünkü çözücü seyrek örüntülerde başarısız olabilir.

## Hızlı çözme

Aramayla en yakın kod kelimesine çözme (@alg:chan-nearest) bir ikili kod için yaklaşık $Mn = n 2^{Rn}$ adım sürer; bu, 1000 uzunluğu için umutsuzdur. A1'in Hamming kodu aramadan kurtulur: sendromu yanlış biti adlandırır. Bu cildin geri kalanı, hızlı çözülmelerine yetecek kadar cebiri olan kodlar kurar. Bölüm 2 doğrusal kodlarla ve onların sendromlarıyla başlar. Kesim II, cebirsel çözücüleri olan Reed-Solomon, BCH ve Reed-Muller kodlarını kurar. Kesim IV ise doğrusal zamanda çözülen genişletici kodları ve en küçük uzaklığın yarısının ötesine geçen listeyle çözücüleri kurar.

## Entropi ve kapasite {#sec:chan-information}

@sec:chan-entropy kısmındaki $h$ fonksiyonu, $x$ olasılıkla 1 olan rastgele bir bitin entropisidir. P5 (Bilgi Teorisi) herhangi bir rastgele değişkenin entropisini, iki rastgele değişkenin karşılıklı bilgisini ve herhangi bir kanalın kapasitesini tanımlar. Shannon teoremini ve karşıtını bu genel biçimde ispatlar; @prop:chan-shannon-converse ile verilen karşıt, ikili simetrik kanalın durumudur.

## Sıkıştıran kodlar {#sec:chan-link-d12 link=D12}

Kaynak kodlaması, yer kazanmak için fazlalığı kaldırır; bu, bu bölümün tersidir. D12, hiçbir kod kelimesi bir başkasının başlangıcı olmayan [[prefix-code|önek kodlarını]] kurar ve verilen harf sıklıkları için en küçük ortalama uzunluğu [[huffman-code|Huffman kodlarının]] verdiğini ispatlar. Bir önek kodunun kod kelimelerinin uzunlukları farklıdır, bu yüzden o bir blok kod değildir.

## Analizde uzaklıklar {#sec:chan-link-n3 link=N3}

N3, [[hamming-distance|Hamming uzaklığıyla]] (@def:ms-hamming-distance) metrik uzayların ilk örneklerinden biri olarak, düzenleme uzaklığının (@def:ms-edit-distance) yanında karşılaşır. Düzenleme uzaklığı eklemeleri ve silmeleri de sayar ve sembol kaybeden ya da ekleyen kanallara uygundur.

::: check chk:chan-limits
1. Tablodaki kodları $\delta$ ve $R$ düzlemine yerleştirin. Hangileri $R = 1 - \delta$ doğrusunun yukarısındadır, hangileri tam doğrunun üzerindedir?
2. Bir ikili kod, uzunluğu 100 olan kelimelerde 10 hatanın her örüntüsünü düzeltmelidir. En küçük uzaklığı en az kaç olmalıdır?
3. A1'in Hamming çözücüsü neden @alg:chan-nearest algoritmasının aramasına ihtiyaç duymaz?
:::
