---
title: Bittiği yer
source: content/D11-olympiad-combinatorics/03-monovariants/06-mono-where-it-ends.md
source_hash: "7ae53e72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düşmeyi bırakan bir monovaryant, kaldığı durumlar hakkında bize bir şey söyler. $f$ hiç artmayan bir doğal sayıysa, $f$ belli bir adımdan sonra sabittir ve sonraki her hamle $f$'yi sabit tutar. Hangi hamlelerin $f$'yi sabit tuttuğunu bildiğimizde sürecin nasıl bittiği hakkında çok şey biliriz. Bölümün son problemi bu fikri kullanır.

## Oslo Bankası

::: example ex:mono-oslo (IMO 2022, Problem 1)
Oslo Bankası alüminyum madenî paralar A ve bronz madenî paralar B basar. Marianne'in her türden $n$ madenî parası var ve bunlar bir satırda, herhangi bir düzende dizilidir. Aynı türden yan yana madenî paralardan oluşan bir diziye zincir denir. $k$ sayısı $1 \le k \le 2n$ olacak şekilde sabittir. Marianne şu hamleyi tekrarlar: soldan $k$. madenî parayı içeren en uzun zinciri alır ve sırasını bozmadan satırın sol ucuna taşır. Her başlangıç satırı için, sürecin en az bir anında soldaki $n$ madenî paranın hepsinin aynı türden olduğu tüm $(n, k)$ ikililerini bulun.
:::

Bu, Oslo'da yapılan olimpiyatın 1. problemiydi [@imo2022]. Problem, $n = 4$, $k = 4$ örneğini verir: AABBBABA, BBBAAABA, AAABBBBA, BBBBAAAA satırları gelir ve ondan sonra satır aynı kalır. @fig:mono-oslo, $n = 4$ ve $k = 5$ ile bir koşuyu gösteriyor.

::: figure fig:mono-oslo {fig=d11-mono-oslo}
Oslo Bankası'nın hamlesi, $n = 4$ ve $k = 5$ için. Üçgen beşinci yeri gösterir. Her satırda çerçeveli zincir beşinci madenî parayı içerir ve bir sonraki satırı vermek için sol uca taşınır. Zincir sayısı 6'dan 5'e, 4'e ve 2'ye düşer; son satırın solunda dört A madenî parası vardır.
:::

Satırı bloklarına, yani en uzun zincirlerine ayırın; komşu blokların türleri farklı olsun. Her hamle bir bloğun tamamını öne alır. Soldaki $n$ madenî paranın hepsi, ancak ve ancak ilk blok kendi türünün $n$ madenî parasının hepsini içeriyorsa, yani satırda 2 blok varsa aynı türdendir. Bu yüzden blok sayısına, $c$'ye bakarız.

## Blok sayısı hiç artmaz

Bloklar türce dönüşümlüdür; bu yüzden ilk ve son blok, ancak ve ancak $c$ tek sayıysa aynı türdendir. Bir hamle, $k$. madenî parayı içeren $X$ bloğunu öne alır. Üç durum vardır.

- $X$ ilk bloktur. Hiçbir şey değişmez ve hiçbir zaman da değişmeyecektir, çünkü $k$. madenî para ilk blokta kalır.
- $X$, ilk ve son blokların kesinlikle arasındadır. İki komşusu aynı türdendir ve $X$ ayrılınca birleşirler: $c$ 2 azalır. Önde $X$, eski ilk blokla aynı türdense onunla birleşir; değilse $X$ yeni bir bloktur. Yani $c$ 1 ya da 2 azalır.
- $X$ son bloktur ve $c \ge 2$. Onu çıkarmak $c$'yi 1 azaltır ve hiçbir blok birleşmez. Önde $X$, ancak ve ancak iki blok aynı türdense, yani $c$ tek sayıysa, eski ilk blokla birleşir. Yani $c$ tek sayıysa 1 azalır, çift sayıysa aynı kalır.

Her durumda $c$ hiç artmaz, dolayısıyla $c$ bir monovaryanttır. Bir doğal sayıdır, bu yüzden belli bir hamleden sonra sabit kalır. Sonraki her hamle ya ilk bloğu alır ve satır bir daha hiç değişmez, ya da $c$ çiftken son bloğu alır. İkinci durumda hamle son bloğu öne koyar ve diğerlerini bir yer sağa kaydırır; böylece blokların sırasını bir adım döndürür.

## Cevap

::: proposition prop:mono-oslo (Oslo Bankası'nın madenî paraları)
“Her başlangıç satırı için sürecin en az bir anında soldaki $n$ madenî paranın hepsi aynı türdendir” önermesi ancak ve ancak $n \le k \le \lceil 3n/2 \rceil$ ise doğrudur.
:::

::: proof
Önce $n \le k \le \lceil 3n/2 \rceil$ olsun. Belli bir hamleden sonra $c$ sabit kalır. $c = 2$ ise işimiz bitti; bu yüzden $c \ge 3$ olduğunu ve hep öyle kaldığını varsayalım ve $c$ sabitlendikten sonraki hamlelere bakalım.

Bir hamlenin ilk bloğu aldığını varsayalım. O zaman ilk blok $k$. madenî parayı içerir, yani en az $k \ge n$ madenî parası vardır. Kendi türünün $n$ madenî parasının hepsini içerir ve satırda 2 blok vardır; bu, $c \ge 3$ ile çelişir.

Demek ki her hamle son bloğu alır ve $c$ çifttir, yani $c \ge 4$. Hamle blokların sırasını bir adım döndürür, bu yüzden $c$ hamle içinde her blok bir kez son blok olur. Son blok her zaman $k$. madenî parayı içerir, yani $k$ ya da daha önceki yerden $2n$ yerine kadar uzanır ve en az $2n - k + 1$ madenî parası vardır. Böylece her bloğun en az $2n - k + 1$ madenî parası vardır. $c \ge 4$ olduğu için en az iki blok A'dan oluşur ve yalnızca $n$ tane A madenî parası vardır. Dolayısıyla $2(2n - k + 1) \le n$, yani $k \ge \frac{3n}{2} + 1$. Bu, $\lceil 3n/2 \rceil$'den büyüktür ve $k$ seçimimizle çelişir. Demek ki sürecin bir anında $c = 2$ olur.

Şimdi $k < n$ olsun. $\mathrm{A}^{n-1}\mathrm{B}^n\mathrm{A}$ ile başlayın; yani $n - 1$ madenî para A, sonra $n$ madenî para B, sonra bir madenî para A. $k$. madenî para ilk bloktadır, bu yüzden satır hiç değişmez ve soldaki $n$ madenî parası $n - 1$ tane A ve bir tane B'dir.

Son olarak $k > \lceil 3n/2 \rceil$ olsun; bu durumda $n \ge 2$ olur. $p = \lceil n/2 \rceil$ ve $q = \lfloor n/2 \rfloor$ yazın; böylece $p + q = n$ ve $q \ge 1$. $\mathrm{A}^p \mathrm{B}^p \mathrm{A}^q \mathrm{B}^q$ ile başlayın. Son blokta $q$ madenî para vardır ve $2n - q + 1 = \lceil 3n/2 \rceil + 1$ yerinden $2n$ yerine kadar olan yerleri doldurur; bu yüzden $k$. madenî parayı içerir. Hamle $\mathrm{B}^q \mathrm{A}^p \mathrm{B}^p \mathrm{A}^q$ satırını verir ve son blok yine $q$ madenî paralıktır. Sonraki hamle $\mathrm{A}^q \mathrm{B}^q \mathrm{A}^p \mathrm{B}^p$ satırını verir; son bloğunda $p \ge q$ madenî para vardır ve bu blok da $k$. madenî parayı içerir. Satırlar dört satırlık bir devirde, $p = q$ ise iki satırlık bir devirde döner; hepsinde 4 blok vardır ve soldaki $n$ madenî para hiçbir zaman aynı türden olmaz.
:::

$n = 4$ için iyi $k$ değerleri 4, 5 ve 6'dır. $n = 5$ için 5'ten 8'e kadardır. Bütün başlangıç satırları üzerinde yapılan bir bilgisayar araması, cevabı 7'ye kadar her $n$ için doğrular. $\lceil 3n/2 \rceil$ üst sınırı ispattan çıktı. İspat onu tahmin etmedi; blokların devri durumu onu zorunlu kıldı ve son kısımdaki satır devri onun doğru olduğunu gösterir.

## Bir sürecin sonunu okumak

İspatın, pek çok problemde işe yarayan bir örüntüsü var. Bir $c$ monovaryantı belli bir adımdan sonra sabit kalır. O zaman sonraki her hamle $c$'yi sabit tutar, yani küçük bir hamle kümesine aittir; burada “ilk bloğu al” ve “$c$ çiftken son bloğu al”. Bu hamleleri sonsuza kadar izlemek yeterince kolaydır ve satırın sondaki biçimini verir. Sonra bu biçimi problemin sayılarıyla karşılaştırırız; ya hedeftir ya da bir sayımı bozar.

Bunun için monovaryantın her adımda düşmesi gerekmez. Yalnızca düşmeyi bırakması gerekir ve bırakmak zorundadır, çünkü hiç artmayan bir doğal sayı yalnızca sonlu kez düşer. Bu, @thm:mono-stops teoreminin daha zayıf bir kullanımıdır: süreç sonsuza kadar sürebilir ama monovaryantı yerine oturur.

::: check chk:mono-where-it-ends
1. Süreci $n = 4$ ve $k = 5$ ile ABABBABA satırından başlatın ve her hamleden sonra blok sayısını yazın.
2. $n = 4$ ve $k = 7$ ile AABBAABB satırının iki hamle sonra geri geldiğini kontrol edin. $n = 5$ ve $k = 9$ ile süreci AAABBBAABB satırından, bir satır geri gelene kadar sürdürün.
3. Orta durumdaki bir hamlenin $c$'yi 2 azaltabildiğini ama hiçbir zaman 3 azaltamadığını açıklayın.
:::
