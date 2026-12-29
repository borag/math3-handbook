---
title: "Hesaplanabilir bir sıralama"
source: content/F13-proof-theory/12-beyond-predicativity/04-impd-notation.md
source_hash: "172df028"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\psi$ fonksiyonu bütün sayılabilir ordinallerin kümesine gerek duyar ve hiçbir program sayılamaz bir ordinali tutamaz. Ama bir program *tarifleri* tutabilir: $0$, $\Omega$, $+$, $\omega^{\cdot}$ ve $\psi$ işaretleriyle yazılan sonlu ifadeler. @sec:pdic-codes kısmındaki gibi, onlar için bir normal biçime ve ikisini karşılaştırmanın bir yoluna ihtiyacımız vardır.

## Hangi ifadeler normaldir

Şimdi üç tür terim vardır: $\Omega$, $\omega^a$ ve $\psi(a)$. Bir ordinalin iki nedenle birçok tarifi olabilir. Birincisi, $\Omega$ ve $\psi$'nin bütün değerleri epsilon sayılarıdır, dolayısıyla $\omega^{\Omega} = \Omega$ ve $\omega^{\psi(a)} = \psi(a)$'dır. İkincisi, $\psi$ uzun aralıklarda sabittir: $\psi(\varphi_2(0)) = \psi(\Omega)$. $\psi(a)$'yı yalnızca $a \in C(a)$ ise alırız, çünkü o zaman $a$, $\psi$ yükselmeden önceki son yerdir. Bu koşul ordinallerden söz eder. İfadeler için, $\psi$'nin $a$'nın içindeki değerleri üzerine bir koşula dönüşür.

::: definition def:impd-notation (Gösterimler) {lean="none: planned in math3-lean with an own type of codes"}
*Terimler*, *gösterimler* ve onların $<$ sıralaması, *boyut* üzerinde, yani $\Omega$, $\omega^{\cdot}$ ve $\psi$ işaretlerinin sayısı üzerinde özyinelemeyle birlikte tanımlanır.

1. Bir gösterim, artmayan terimlerin sonlu bir toplamıdır. Boş toplam $0$'dır. Bir $a$ gösterimi için $K(a)$, $a$'da başka hiçbir $\psi$'nin içinde olmadan geçen bütün $\psi(b)$'lerin kümesi olsun.
2. $\Omega$ bir terimdir. $a$ bir gösterimse, $a$ tek bir $\Omega$ ya da $\psi(b)$ terimi olmadıkça, $\omega^a$ bir terimdir. $K(a)$'daki her $\psi(b)$ için $b < a$ ise $\psi(a)$ da bir terimdir.
3. Toplamlar soldan, terim terim karşılaştırılır. Kısa toplamın bütün terimleri uyuşuyorsa kısa olan daha küçüktür. Terimler için: $a < b$ ise $\omega^a < \omega^b$, $a < b$ ise $\psi(a) < \psi(b)$ ve her zaman $\psi(a) < \Omega$ olur. $e$, $\Omega$ ya da $\psi(c)$ ise: $a < e$ olduğunda $\omega^a < e$, $e < a$ olduğunda $e < \omega^a$ olur.
:::

Son kural $\omega^a$'yı $e = \omega^e$ ile karşılaştırır. Burada $a$ ile $e$ hiçbir zaman eşit değildir, çünkü $\omega^e$ bir terim değildir. Her kural, birlikte daha az işareti olan iki ifadeye götürür, dolayısıyla karşılaştırma biter. $\omega^0$ için $1$ yazarız; @eq:impd-base-omega içindeki gibi, $\Omega \cdot 2$ ve $\Omega^2$'yi de bu ordinallerin gösterimleri için yazarız.

::: example ex:impd-notation-compare (İki gösterim ve gösterim olmayan bir ifade)
*$\psi(\Omega + \psi(\Omega))$'yı $\psi(\Omega \cdot 2)$ ile karşılaştırın.* İkisi de gösterimdir. Birincisi için $K(a) = \{ \psi(\Omega) \}$'dır ve $\Omega < \Omega + \psi(\Omega)$'dır. $\Omega + \psi(\Omega)$ ve $\Omega + \Omega$ argümanlarını karşılaştırırız. Birinci terimler uyuşur, sonra $\psi(\Omega) < \Omega$'dır. Demek ki birinci gösterim daha küçüktür. Değerler, @exr:impd-psi-omega-plus gereğince, $\kappa = \varphi_2(0)$ olmak üzere $\varepsilon_{\kappa + \kappa}$ ve $\varphi_2(1)$'dir.

*$\psi(\psi(\Omega))$ ifadesi bir gösterim değildir*, çünkü $\Omega < \psi(\Omega)$ yanlıştır. Ordinal olarak $\psi(\kappa) = \kappa$'dır ve gösterimi $\psi(\Omega)$'dır (@fig:impd-notation).
:::

::: figure fig:impd-notation {fig=f13-impd-notation width=0.95}
Ağaç olarak üç ifade: $\psi(\Omega + \psi(\Omega))$, $\psi(\Omega \cdot 2)$ ve $\psi(\psi(\Omega))$. Her düğüm bir işarettir ve bir toplamın terimleri onun altında yan yana durur. Üçüncü ağaç bir gösterim değildir: İçteki $\psi$'nin argümanı dıştakinin argümanından küçük değildir.
:::

## Teorem

Her gösterimin bir *değeri* vardır: İşaretlerini ordinaller ve işlemler olarak okuyun.

::: theorem thm:impd-notation (Kurulan ordinaller için gösterimler) {lean="none: planned in math3-lean with an own type of codes"}

1. $a$ ve $b$ gösterimleri için, ancak ve ancak $a$'nın değeri $b$'nin değerinden küçükse $a < b$ geçerlidir. Demek ki farklı gösterimlerin değerleri farklıdır.
2. Gösterimlerin değerleri tam olarak $C(\varepsilon_{\Omega + 1})$'in elemanlarıdır.
3. $\Omega$'nın altındaki gösterimlerin değerleri tam olarak $\psi(\varepsilon_{\Omega + 1})$'in altındaki ordinallerdir.
4. İfadelerin kodları olarak sayılar için “$x$ bir gösterimdir” ve “$x < y$” ilkel özyinelemelidir.
:::

::: proof
İspat kümeler teorisindedir. $a$'nın değeri için de $a$ yazarız. Bütün değerler $\varepsilon_{\Omega + 1}$'in altındadır, çünkü $\psi$'nin değerleri sayılabilirdir.

*Adım 1: normal biçim koşulu.* $a$'nın boyutu için $|a|$ yazarız. $a$, boyutu en çok $|a|$ olan bütün gösterim ikilileri için madde 1'in geçerli olduğu bir gösterim olsun. $|a|$ üzerinde tümevarımla şunu gösteririz:
$$ a \in C(a) \quad \Longleftrightarrow \quad b < a \text{, her } \psi(b) \text{ için, ait olduğu küme: } K(a) . $$ {#eq:impd-normal-psi}
Sağ taraf geçerli olsun ve $\psi(b) \in K(a)$ olsun. $\psi(b)$ bir gösterim ve $|b| < |a|$ olduğundan tümevarımla $b \in C(b)$'dir. $b < a$'dan $b \in C(a)$, sonra $\psi(b) \in C(a)$ elde ederiz. $a$ ise $K(a)$'dan, $0$'dan ve $\Omega$'dan toplamlar ve $\omega$'nın kuvvetleriyle yapılmıştır, dolayısıyla $a \in C(a)$ olur. Şimdi $a \in C(a) = D_{\psi(a)}$ olsun. @lem:impd-closed içindeki madde 1 gereğince bu küme, $a$ ile birlikte onun normal biçiminin terimlerini ve onların üslerini de içerir. Bu yolla $K(a)$'daki her $\psi(b)$'ye varırız. Demek ki $\psi(b) < \psi(a)$, dolayısıyla $b < a$ olur.

*Adım 2: madde 1.* İki boyutun büyüğü üzerinde, büyük boyut aynıysa toplamları üzerinde tümevarım kullanırız. @def:impd-notation içindeki madde 3'ün kurallarının değerler için doğru olduğunu gösteririz. Bu yeterlidir, çünkü hem ifadeler hem ordinaller için $a < b$, $a = b$ ve $b < a$'dan tam olarak biri geçerlidir.

- *İkisi birden tek bir terim olmayan iki toplam.* Farklı toplamlardan iki terimin boyutları toplamı daha küçüktür, aynı toplamdan iki terimin boyutları daha küçüktür. Demek ki terimlerin sıralaması değerlerinin sıralamasıdır ve @prop:oar-normal-compare uygulanır.
- *$\omega^a$ ve $\omega^b$.* $a$ ve $b$ için iki boyut da daha küçüktür.
- *$\omega^a$ ve $e = \omega^e$.* $a$ ve $e$ için büyük boyut artmaz, toplam ise azalır.
- *$a < b$ olmak üzere $\psi(a)$ ve $\psi(b)$.* $a$ ve $b$ için ve adım 1'de $a$ için geçen bütün ikililer için büyük boyut daha küçüktür. Demek ki $a \in C(a) \subseteq C(b)$ ve $\psi(a) < \psi(b)$ olur. Her zaman $\psi(a) < \Omega$'dır.

*Adım 3: madde 2.* $N$ bütün değerlerin kümesi olsun. $\psi(a)$ bir gösterimse $a < \varepsilon_{\Omega + 1}$'dir. Demek ki boyut üzerinde tümevarımla $N \subseteq C(\varepsilon_{\Omega + 1})$ olur. Öbür yön için, $\alpha \le \varepsilon_{\Omega + 1}$ üzerinde tümevarımla $C(\alpha) \subseteq N$ olduğunu gösteririz. $N \cap C(\alpha)$'nın, $C(\alpha)$'nın @def:impd-psi içindeki üç özelliğini taşıması yeterlidir. İlk ikisi açıktır: Bir toplamda daha büyük bir terimden önceki terimler yok olur ve $\omega^e = e$'dir. Üçüncüsü için $\xi < \alpha$, $N \cap C(\alpha)$'da olsun. $C(\xi)$ kümesinin $\xi$'nin üstünde elemanları vardır, çünkü $\Omega$, $\omega^{\Omega + 1}$, $\omega^{\omega^{\Omega + 1}}, \dots$ dizisinin $\varepsilon_{\Omega + 1}$'in altında bir sınırı yoktur. $\xi'$, $C(\xi)$'nin $\xi' \ge \xi$ olan en küçük elemanı olsun. $C(\xi) = D_{\psi(\xi)}$'nin hiçbir elemanı $\xi$ ile $\xi'$ arasında değildir. Demek ki $\psi(\xi)$, $\xi'$ için de @eq:impd-psi-least koşulunu sağlar ve $\psi(\xi') = \psi(\xi)$ olur. O zaman $C(\xi') = C(\xi)$, $\xi'$'yü içerir. $\xi$ için hipotez gereğince $\xi'$ ordinalinin bir $a$ gösterimi vardır. Adım 1 gereğince $\psi(a)$ bir gösterimdir ve değeri $\psi(\xi)$'dir.

*Adım 4: madde 3 ve 4.* @lem:impd-closed gereğince $C(\varepsilon_{\Omega + 1})$'in $\Omega$'nın altındaki elemanları, $\psi(\varepsilon_{\Omega + 1})$'in altındaki ordinallerdir. Tanım, boyut üzerinde bir özyinelemedir ve baktığı bütün ifadeler verilenlerin parçalarıdır.
:::

Demek ki [[bachmann-howard-ordinal|Bachmann-Howard ordinalinin]] altındaki ordinaller, hesaplanabilir bir sıralaması olan belirli sonlu dizgelerle aynı şeydir. $\psi$'nin tanımında $\Omega$ sayılamaz bir ordinaldir. Gösterimlerde ise yalnızca, bütün $\psi(a)$'lardan büyük olan bir işarettir. $\mathsf{ID}_1$ gibi bir teori dizgelerden söz edebilir ve sayılamaz bir şey bilmesi gerekmez. $\Omega$'nın bir iyi sıralama olduğunun bir ispatı yerine, $\Omega$'nın *altındaki* kısmın öyle olduğunun bir ispatına ihtiyacı vardır. Bu, @sec:impd-lower kısmının görevidir.

::: check chk:impd-notation

1. Bunların hangileri gösterimdir: $\omega^{\Omega + 1}$, $\omega^{\psi(0)}$, $\psi(\psi(0))$, $\psi(\psi(\Omega) + 1)$?
2. Hangisi daha büyüktür: $\psi(\omega^{\Omega + 1})$ mi, $\omega^{\psi(\Omega \cdot 2) + 1}$ mi?
3. İspat, $\varepsilon_{\Omega + 1}$'in $C(0)$'ın elemanlarının bir limiti olduğunu nerede kullanır?
:::
