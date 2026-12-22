---
title: Tamlığın ne verdiği ve ne vermediği
source: content/F2-logic/07-first-order-completeness/07-henk-consequences.md
source_hash: "f4a07875"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tamlık teoremi, her anlamsal sonucun bir türetimi olduğunu söyler. Bu kısım programlar hakkında biri olumlu, biri olumsuz iki sonuç çıkarır, sonra teoremi Bölüm 11'deki eksiklik teoremiyle karşılaştırır.

## Geçerli cümleleri listelemek

$\mathcal{L}$ sonlu bir dil olsun. Bir türetim, formüllerden oluşan sonlu bir ağaçtır, bu yüzden bir sembol dizgisi olarak yazılabilir. Bölüm 6'daki denetleyici (@alg:fnd-eigenvariable) verilen bir ağacın türetim olup olmadığına karar verir ve onun açık varsayımlarını döndürür.

::: proposition prop:henk-listable (Geçerli cümleler listelenebilir)
$\mathcal{L}$ sonlu bir dil olsun. Sonsuza kadar çalışan ve $\mathcal{L}$ cümlelerini yazdıran öyle bir program vardır ki yazdırdığı cümleler tam olarak $\mathcal{L}$'nin geçerli cümleleridir.
:::

::: proof
Program (@fig:henk-listing), $\mathcal{L}$'nin sembolleri, mantıksal semboller ve ağaçları yazmaya yarayan semboller üzerindeki bütün dizgileri uzunluk sırasına göre gözden geçirir. Aynı uzunluktaki dizgiler sabit bir sırayla gelir. Değişkenler $v_0, v_1, \dots$ olarak alınır ve $v_i$ değişkenini $i$'nin rakamlarıyla yazarız, böylece sembol kümesi sonlu olur. Program her dizgi için önce bunun formüllerden oluşan bir ağacı yazıp yazmadığını sınar, sonra denetleyiciyi bu ağaç üzerinde çalıştırır. Ağaç açık varsayımı olmayan bir türetim ise ve sonucu bir cümle ise program bu sonucu yazdırır. Yazdırılan her $\sigma$ cümlesi için $\vdash \sigma$ olur, dolayısıyla sağlamlık gereğince $\sigma$ geçerlidir. Tersine, $\sigma$ geçerli olsun. @cor:henk-strong-completeness gereğince $\vdash \sigma$ olur, yani $\sigma$'nın açık varsayımı olmayan bir $D$ türetimi vardır. $D$'nin dizgisi sıranın bir yerinde gelir ve program o anda $\sigma$'yı yazdırır.
:::

::: figure fig:henk-listing {fig=f2-henk-listing width=0.95}
@prop:henk-listable önermesindeki program. Dizgiler soldan sabit bir sırayla girer. Bölüm 6'daki denetleyici, açık varsayımı olmayan bir türetim olmayan her dizgiyi reddeder. Program, türetim olan her dizginin sonucunu yazdırır. Geçerli bir cümle sonlu bir süre sonra yazdırılır, ancak bu süreyi önceden hiçbir sınır belirlemez. Geçerli olmayan bir cümle için program bunu asla söylemez.
:::

Aksiyomlarını bir programın listeleyebildiği bir $T$ teorisi için de aynı ispat işler: aşama $n$'de ilk $n$ dizgiyi, izin verilen açık varsayımlar olarak ilk $n$ aksiyomla denetleyin. Program tam olarak $T \models \sigma$ olan $\sigma$ cümlelerini yazdırır. Hesaplanabilirlik teorisinin diliyle, $T$'nin sonuçlarının kümesi *hesaplanabilir biçimde sayılabilirdir*. F5 Hesaplanabilirlik bu kavrama kesin biçimini verir.

## Geçerlilik karara bağlanamaz

Geçerliliğe karar vermek için bir programın her cümlede evet ya da hayır cevabıyla durması gerekir. @prop:henk-listable önermesindeki program geçerli cümlelerde evet diyerek durur, ama öbürlerinde hiçbir cevap vermez. İkinci bir program, sonlu yapılar arasında bir karşı model arayabilir. Bu yapılar listelenebilir ve @alg:fol-eval ile denetlenebilir. Ama geçerli olmayan bazı cümleler her sonlu yapıda doğrudur. Şu cümleyi alın:
$$ \sigma = \forall x \, \forall y \, (f(x) = f(y) \to x = y) \to \forall y \, \exists x \, (f(x) = y) . $$
Sonlu bir yapıda, evrenden kendisine giden birebir bir fonksiyon örtendir, bu yüzden $\sigma$ doğrudur. $f$'nin $n \mapsto n + 1$ dönüşümü olduğu $\mathbb{N}$ yapısında $\sigma$ yanlıştır, çünkü $0$, $f$'nin bir değeri değildir. Demek ki $\sigma$ geçerli değildir, ama ne $\sigma$'nın bir türetimi ne de sonlu bir karşı model vardır. İki arama da $\sigma$ üzerinde sonsuza kadar çalışır.

Bu, iki aramanın bir kusuru değildir. Alonzo Church, birinci mertebeden cümlelerin geçerliliğine hiçbir programın karar veremediğini ispatladı [@church1936]. Alan Turing de bunu makineleriyle bağımsız olarak ispatladı [@turing1937]. Sonuç uygun sonlu diller için doğrudur ve onu burada ispatsız olarak ifade ediyoruz.

::: theorem thm:henk-church (Church teoremi, ispatsız)
Öyle sonlu bir $\mathcal{L}$ dili vardır ki hiçbir program, $\mathcal{L}$'nin her $\sigma$ cümlesi için $\sigma$'nın geçerli olup olmadığına karar veremez.
:::

İspat, programın kesin bir tanımını gerektirir. F5 Hesaplanabilirlik bunu ispatla birlikte verir. @prop:henk-listable ile birlikte bu teorem, geçerli *olmayan* cümlelerin bir program tarafından listelenemeyeceğini gösterir. Listelenebilselerdi, iki listeyi yan yana çalıştırır ve $\sigma$ birinde görünene kadar beklerdik. Bu da geçerliliğe karar verirdi. Demek ki tamlık teoremi her geçerli cümle için bir ispat verir, ama bir cümlenin geçerli olmadığını göstermek için bir yöntem vermez. Önerme mantığı farklıdır. Orada bir doğruluk tablosu her formüle karar verir ve türetim araması her zaman durabilir.

## Tamlık ve eksiklik

Bölüm 11, Gödel'in eksiklik teoremini ispatlar: bir programın listeleyebildiği ve aritmetiğin küçük bir parçasını içeren her tutarlı $T$ teorisi için $T \nvdash \sigma$ ve $T \nvdash \neg \sigma$ olan bir $\sigma$ cümlesi vardır. İki teoremin yazarı aynıdır, adları da benzerdir, ama çelişmezler.

Tamlık teoremi mantık hakkındadır. Her teori için $\vdash$ ile $\models$ bağıntılarının aynı olduğunu söyler. Eksiklik teoremi ise belirli teoriler hakkındadır. Böyle bir teorinin her cümleye karar vermediğini söyler. Tamlıkla birlikte, $T \nvdash \sigma$ demek $T \cup \{\neg \sigma\}$ kümesinin bir modeli olması demektir. $T \nvdash \neg \sigma$ demek de $T \cup \{\sigma\}$ kümesinin bir modeli olması demektir. Yani $\sigma$, $T$'nin bazı modellerinde doğru, bazılarında yanlıştır. $\mathbb{N}$ yapısı modellerden biridir ve $\sigma$'yı ya da $\neg \sigma$'yı doğru yapar. Dolayısıyla ikisinden biri, $\mathbb{N}$'de doğru olan ve $T$'den türetilemeyen bir cümledir. Öbür modeller, Bölüm 10'daki standart olmayan modellerdir ve onların var olmasını zorunlu kılan şey tamlıktır.

Kompaktlık, tamlık teoreminin öbür ana sonucudur. Bir türetimin sonlu sayıda açık varsayımı vardır. Bu yüzden bir teori tutarsızsa, bir sonlu parçası da tutarsızdır. @cor:henk-strong-completeness gereğince, bir teorinin her sonlu parçasının bir modeli varsa teorinin kendisinin de bir modeli vardır. Bölüm 8 bu kompaktlık teoremini ispatlar ve modellerin büyüklükleri için sonuçlarını çıkarır.

::: check chk:henk-consequences
1. @prop:henk-listable önermesindeki program neden “önce uzunluğa göre, sonra sabit bir sırayla” düzenini kullanmalıdır, “önce $\forall$ ile başlayan bütün dizgiler” düzenini neden kullanamaz?
2. $\forall x \, \forall y \, (f(x) = f(y) \to x = y) \to \exists x \, (x = x)$ cümlesi geçerli midir? @prop:henk-listable önermesindeki program bunu yazdırır mı?
3. Bir programın listeleyebildiği bir $T$ teorisi her cümleye karar versin: her $\sigma$ için $T \vdash \sigma$ ya da $T \vdash \neg \sigma$. $T$ tutarlı olduğunda, her $\sigma$ cümlesi için $T \vdash \sigma$ olup olmadığına karar veren bir program tarif edin.
:::
