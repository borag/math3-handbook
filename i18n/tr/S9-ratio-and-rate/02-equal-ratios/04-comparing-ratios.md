---
title: Oranları karşılaştırmak
source: content/S9-ratio-and-rate/02-equal-ratios/04-comparing-ratios.md
source_hash: "364ef3c2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:eqr-opening içindeki iki sürahiye dönelim. A sürahisinde her 3 bardak suya karşılık 2 bardak şurup var. B sürahisinde her 5 bardak suya karşılık 3 bardak şurup var. Oranlardan hiçbiri ötekinin ölçeklenmiş bir kopyası değildir: $3 \div 2 = 1.5$ ama $3 \times 1.5 = 4.5$ ve bu 5 değildir. Yani karışımlar aynı değildir. Hangisi daha koyu? Bu kısım her karışım için tek bir sayı verir. Böylece iki karışımı, iki sayıyı karşılaştırır gibi karşılaştırabiliriz.

## Her oran için bir sayı

A sürahisinde her 3 bardak suya karşılık 2 bardak şurup var. Yani her bir bardak suya $2 \div 3 = \tfrac{2}{3}$ bardak şurup düşer. B sürahisinde her bir bardak suya $3 \div 5 = \tfrac{3}{5}$ bardak şurup düşer.

::: definition def:eqr-value (Oranın değeri) {lean="none: school name for the quotient a / b; the proposition below gives the content"}
$b$ sayısı 0'dan büyük olmak üzere, $a : b$ için **oranın değeri** $a \div b = \tfrac{a}{b}$ sayısıdır. İkinci niceliğin 1 birimine karşılık birinci niceliğin ne kadar olduğunu söyler.
:::

$2 : 3$ oranının değeri $\tfrac{2}{3}$, $3 : 5$ oranının değeri $\tfrac{3}{5} = 0.6$'dır. $4 : 6$ oranının değeri $\tfrac{4}{6} = \tfrac{2}{3}$'dir ve $2 : 3$ oranının değeriyle aynıdır. Bu bir rastlantı değildir: $4 : 6$ ile $2 : 3$ denktir. $6 : 2$ oranının değeri 3, $2 : 6$ oranının değeri $\tfrac{1}{3}$'dir. Yani terimlerin sırası, oranı değiştirdiği gibi değeri de değiştirir.

::: proposition prop:eqr-values (Eşit değerler)
0'dan büyük sayıların $a : b$ ve $c : d$ oranları ancak ve ancak değerleri eşitse, yani $\tfrac{a}{b} = \tfrac{c}{d}$ ise denktir.
:::

::: proof
İspatlanacak iki şey var. Önce oranların denk olduğunu varsayalım. O zaman $c = k \times a$ ve $d = k \times b$ olan bir $k$ sayısı vardır. Yani $\tfrac{c}{d} = \tfrac{k \times a}{k \times b}$. Bir kesrin payını ve paydasını aynı sayıyla çarparsanız denk bir kesir elde edersiniz. Bu yüzden $\tfrac{c}{d} = \tfrac{a}{b}$ olur ve değerler eşittir.

İkinci olarak değerlerin eşit olduğunu varsayalım: $\tfrac{a}{b} = \tfrac{c}{d}$. $k = c \div a$ diyelim, böylece $c = k \times a$ olur. $d = k \times b$ olduğunu göstermeliyiz. $\tfrac{c}{d}$ değeri $c$'nin $d$'ye bölümüdür, yani $d$, $c$'nin değere bölümüdür. Değer $\tfrac{a}{b}$ olduğundan $d = c \div \tfrac{a}{b} = c \times \tfrac{b}{a} = (c \div a) \times b = k \times b$ olur. Böylece aynı $k$ sayısı $a$'yı $c$'ye ve $b$'yi $d$'ye götürür ve oranlar denktir.
:::

Bu önerme her zaman işe yarayan bir sınama verir. İki oranın denk olup olmadığını sınamak için değerlerini bulun ve karşılaştırın. $6 : 8$ ve $9 : 12$ oranlarının değerleri de 0.75'tir, bu yüzden $6 : 8 = 9 : 12$. $3 : 4$ ve $5 : 6$ oranlarının değerleri 0.75 ve yaklaşık 0.83'tür, bu yüzden bu oranlar denk değildir.

## Değere göre karşılaştırmak

İki oran aynı nicelikleri aynı sırayla karşılaştırıyorsa, değeri büyük olan oranda ikinci niceliğin her birimine karşılık birinci nicelik daha fazladır. @fig:eqr-values iki sürahinin değerlerini bir sayı doğrusu üzerine yerleştirir.

::: figure fig:eqr-values {fig=s9-eqr-values width=0.85}
Oranların değerleri bir sayı doğrusu üzerinde. $3 : 5$ oranının değeri 0.6'dır. $2 : 3$ ve $4 : 6$ oranlarının değeri aynıdır: $\tfrac{2}{3}$, bu yüzden aynı noktadadırlar.
:::

A sürahisinin değeri yaklaşık 0.67 olan $\tfrac{2}{3}$, B sürahisinin değeri 0.6'dır. A sürahisinde her bardak suya daha çok şurup düşer, bu yüzden A sürahisi daha koyudur. Bölümün başında bütünün parçalarıyla bulduğumuz cevap budur.

::: example ex:eqr-compare-value (İki boya)
P boyasında her 4 litre beyaza karşılık 5 litre kırmızı var. Q boyasında her 6 litre beyaza karşılık 7 litre kırmızı var. Hangi boya daha kırmızıdır?

Adım 1. İki oranı da aynı sırayla yazın: kırmızı, beyaz. P, $5 : 4$ ve Q, $7 : 6$ olur.

Adım 2. Değerleri bulun. $5 \div 4 = 1.25$ ve $7 \div 6$ yaklaşık 1.17'dir.

Adım 3. Karşılaştırın. P'de her litre beyaza karşılık daha çok kırmızı var, bu yüzden P boyası daha kırmızıdır.
:::

## Ortak terimle karşılaştırmak

İki kesir için ortak payda bulduğunuz gibi, iki orandaki bir terimi aynı yapabilirsiniz. $2 : 3$ ve $3 : 5$ oranlarının ilk terimleri 2 ve 3'tür, ortak katları da 6'dır. A sürahisini 3 ile, B sürahisini 2 ile çarpın: $2 : 3 = 6 : 9$ ve $3 : 5 = 6 : 10$. Şimdi @fig:eqr-common-term içindeki gibi iki sürahide de 6 bardak şurup vardır.

::: figure fig:eqr-common-term {fig=s9-eqr-common-term width=0.85}
Ortak terim. (a) A sürahisi $6 : 9$ olarak. (b) B sürahisi $6 : 10$ olarak. Şurup aynıdır, B sürahisinde su daha çoktur, bu yüzden B sürahisi daha açıktır.
:::

Şurup aynıysa, suyu az olan sürahi daha koyudur. A sürahisinde 9 bardak, B sürahisinde 10 bardak su vardır. Yani A sürahisi daha koyudur ve bu, değerlerle uyuşur. İkinci terimleri de aynı yapabilirsiniz: $2 : 3 = 10 : 15$ ve $3 : 5 = 9 : 15$. Su aynıyken A sürahisinde şurup daha çoktur.

::: example ex:eqr-compare-common (İki sınıf)
X sınıfında her 15 erkeğe karşılık 12 kız var. Y sınıfında her 10 erkeğe karşılık 8 kız var. İki sınıfta kızların erkeklere oranı aynı mı?

Adım 1. Bir ortak terim seçin. İlk terimler 12 ve 8'dir, 24 de bir ortak kattır.

Adım 2. İki oranı da ölçekleyin. $12 : 15 = 24 : 30$ ve $8 : 10 = 24 : 30$.

Adım 3. Karşılaştırın. Oranlar aynıdır, yani iki sınıfta kızların erkeklere oranı aynıdır. En sade biçimde ikisi de $4 : 5$'tir.
:::

::: pitfall pit:eqr-one-term (Tek bir terimi karşılaştırmayın)
Leo, B sürahisinde 3 bardak, A sürahisinde yalnızca 2 bardak şurup olduğu için B'nin daha koyu olduğunu söylüyor. Tek bir terime bakıyor ve ötekini unutuyor. Oran iki niceliğin karşılaştırmasıdır, bu yüzden iki terimi de kullanmalısınız: değerleri kullanın ya da bir terimi aynı yapın. İki oranın da aynı sırada olduğunu kontrol edin. Şurubun suya oranının değeri ile suyun şuruba oranının değeri ters sonuçlar verir.
:::

::: check chk:eqr-comparing-ratios
1. $3 : 4$, $9 : 12$ ve $4 : 3$ oranlarının değerlerini bulun. Hangi iki oran denktir?
2. R meyve suyunda her 5 bardak suya karşılık 2 bardak portakal var. S meyve suyunda her 7 bardak suya karşılık 3 bardak portakal var. Hangi meyve suyu daha koyudur? Değerleri kullanın.
3. İkinci soruyu ortak bir ilk terimle yeniden cevaplayın.
4. Mai'nin karışımında kumun çimentoya oranı $5 : 2$'dir. Leo'nun karışımında çimentonun kuma oranı $1 : 3$'tür. Kimin karışımında her kova çimentoya karşılık daha çok kum var?
:::
