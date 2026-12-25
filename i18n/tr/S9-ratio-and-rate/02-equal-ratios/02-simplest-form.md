---
title: En sade biçim
source: content/S9-ratio-and-rate/02-equal-ratios/02-simplest-form.md
source_hash: "19364bd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir sınıfta 12 kız ve 18 erkek öğrenci var. Kızların erkeklere oranı $12 : 18$'dir. Bu oran doğrudur ama gözünüzde canlandırmak zordur. İki terimi de 2'ye bölün, $6 : 9$ elde edersiniz. İki terimi de 3'e bölün, $2 : 3$ elde edersiniz. Şimdi resim kolay: her 2 kıza karşılık 3 erkek var. @prop:eqr-same-mix gereğince bu üç oran birbirine denktir ve en küçük sayılarla yazılmış olanı $2 : 3$'tür.

## En büyük ortak bölen

$12 : 18$ oranından $2 : 3$ oranına tek adımda gidebilirsiniz. 12 ile 18'in en büyük ortak böleni 6'dır. @fig:eqr-gcf içindeki gibi kızları altışarlı kutulara, erkekleri de altışarlı kutulara koyun. 2 kız kutusu ve 3 erkek kutusu olur. Demek ki $12 : 18 = 2 : 3$.

::: figure fig:eqr-gcf {fig=s9-eqr-gcf width=0.85}
12 kız ve 18 erkek, altışarlı kutularda. 2 kız kutusu ve 3 erkek kutusu var, yani $12 : 18 = 2 : 3$. Kutularda 6 bulunur, çünkü 6, 12 ile 18'in en büyük ortak bölenidir.
:::

::: definition def:eqr-simplest (En sade biçim) {lean="none: school language; the proposition below gives the content"}
Terimlerinin 1'den büyük bir ortak böleni yoksa, doğal sayılardan oluşan bir oran **en sade biçim**indedir.
:::

$2 : 3$ oranı en sade biçimdedir, çünkü 2 ile 3'ün tek ortak böleni 1'dir. $6 : 9$ oranı en sade biçimde değildir, çünkü 3, 6 ile 9'un ortak bölenidir. $4 : 9$ oranı, 4 de 9 da asal sayı olmadığı hâlde, en sade biçimdedir. 4'ün çarpanları 1, 2 ve 4'tür, 9'un çarpanları 1, 3 ve 9'dur ve iki listede de bulunan tek sayı 1'dir.

::: proposition prop:eqr-gcf (En büyük ortak bölenle bölün)
$a$ ve $b$, 0'dan büyük doğal sayılar olsun ve $g$ bunların en büyük ortak böleni olsun. O zaman $a \div g : b \div g$ oranı $a : b$ oranına denktir ve en sade biçimdedir.
:::

::: proof
$a \div g : b \div g$ oranı, iki terimi de aynı sayıya böldüğümüz için @prop:eqr-same-mix gereğince $a : b$ oranına denktir. Şimdi terimlerinin hâlâ 1'den büyük bir $f$ ortak böleni olduğunu varsayalım. O zaman $a \div g$, bir doğal sayının $f$ katıdır, dolayısıyla $a$, bir doğal sayının $f \times g$ katıdır. Aynı biçimde $b$ de bir doğal sayının $f \times g$ katıdır. Yani $f \times g$, $a$ ile $b$'nin bir ortak bölenidir ve $g$'den büyüktür. Bu mümkün değildir, çünkü $g$ en büyük ortak bölendir. Demek ki terimlerin 1'den büyük bir ortak böleni yoktur.
:::

::: example ex:eqr-simplify (Bir oranı sadeleştirmek)
$24 : 36$ oranını en sade biçimde yazın.

Adım 1. En büyük ortak böleni bulun. 24'ün çarpanları 1, 2, 3, 4, 6, 8, 12, 24'tür. 36'nın çarpanları 1, 2, 3, 4, 6, 9, 12, 18, 36'dır. En büyük ortak bölen 12'dir.

Adım 2. İki terimi de 12'ye bölün. $24 \div 12 = 2$ ve $36 \div 12 = 3$.

Adım 3. Cevabı yazın. $24 : 36 = 2 : 3$.
:::

Küçük adımlarla da bölebilirsiniz: $24 : 36 = 12 : 18 = 6 : 9 = 2 : 3$. Bu işe yarar ama ortak bölen kalmayana kadar devam etmelisiniz.

Üç terimli bir oranın da en sade biçimi vardır. 6, 9 ve 15'in en büyük ortak böleni 3'tür, bu yüzden $6 : 9 : 15 = 2 : 3 : 5$.

## Ondalık gösterimler ve kesirler

Bir tarif, her 2 su bardağı un için 1.5 su bardağı süt kullanıyor. $1.5 : 2$ oranı doğrudur ama doğal sayılardan oluşan bir oranı okumak daha kolaydır. İki terimi de 2 ile çarpın: $1.5 \times 2 = 3$ ve $2 \times 2 = 4$. Demek ki $1.5 : 2 = 3 : 4$, tıpkı @fig:eqr-decimals içindeki gibi.

::: figure fig:eqr-decimals {fig=s9-eqr-decimals width=0.85}
Bir oranı doğal sayılara çevirmek. (a) $1.5 : 2$ oranını 2 ile çarpınca $3 : 4$ olur. (b) $\tfrac{1}{2} : \tfrac{3}{4}$ oranını 4 ile çarpınca $2 : 3$ olur.
:::

Ondalık gösterimlerde iki terim de doğal sayı olana kadar 10, 100 ya da 1000 ile çarpın, sonra sadeleştirin. Kesirlerde ortak paydayla çarpın. $\tfrac{1}{2} : \tfrac{3}{4}$ oranında ortak payda 4'tür ve $\tfrac{1}{2} \times 4 = 2$, $\tfrac{3}{4} \times 4 = 3$. Demek ki $\tfrac{1}{2} : \tfrac{3}{4} = 2 : 3$.

::: example ex:eqr-decimals (Ondalık gösterimlerden oluşan bir oran)
0.6 m uzunluğunda bir ip ve 1.5 m uzunluğunda bir ip var. Uzunlukların oranını en sade biçimde yazın.

Adım 1. Doğal sayılar elde edin. İki terimi de 10 ile çarpın: $0.6 : 1.5 = 6 : 15$.

Adım 2. Sadeleştirin. 6 ile 15'in en büyük ortak böleni 3'tür, bu yüzden $6 : 15 = 2 : 5$.

Adım 3. Kontrol edin. $0.6 \div 2 = 0.3$ ve $1.5 \div 5 = 0.3$, yani iki ip de 0.3 m'lik parçalardan oluşur: 2 parça ve 5 parça.
:::

Nicelikler farklı birimlerdeyse, @sec:order-and-units kısmında olduğu gibi önce hepsini tek bir birime çevirin. 50 cm'nin 2 m'ye oranı $50 : 200$'dür ve bu, en sade biçimde $1 : 4$'tür.

::: pitfall pit:eqr-stop-early (Çok erken durmayın)
Leo $18 : 27$ oranını sadeleştiriyor ve iki terimi de 3'e bölüyor. $6 : 9$ buluyor ve duruyor. Ama 3, hâlâ 6 ile 9'un ortak bölenidir, bu yüzden $6 : 9$ en sade biçimde değildir. En sade biçim $2 : 3$'tür. En büyük ortak bölenle bölün ya da durmadan önce cevapta ortak bölen olup olmadığını kontrol edin.
:::

::: check chk:eqr-simplest-form
1. $15 : 25$ ve $28 : 42$ oranlarını en sade biçimde yazın.
2. $8 : 15$ en sade biçimde midir? Açıklayın.
3. $2.5 : 4$ oranını, doğal sayılardan oluşan en sade bir oran olarak yazın.
4. $\tfrac{2}{3} : \tfrac{5}{6}$ oranını, doğal sayılardan oluşan en sade bir oran olarak yazın.
5. 400 g'ın 1 kg'a oranını en sade biçimde yazın.
:::
