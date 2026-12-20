---
title: Esas ideal bölgesi üzerinde modüller ve Smith normal biçimi
source: content/A4-rings/09-pid-modules/index.md
source_hash: "4a2d590f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki ciltler matrisleri iki kez köşegen bir biçime indirger. A2, Bölüm 7, $F[x]$ üzerinde bir matrisi, yani bir operatörün $xI - A$ matrisini indirger ve rasyonel kanonik biçimi okur. A3, Bölüm 8, tam sayılardan oluşan bir matrisi, yani bir değişmeli grubun bağıntılarını indirger ve grubun yapısını okur. İki ispat neredeyse kelimesi kelimesine aynıdır. İkisi de kalanlı bölme yapar ve ikisi de elemanları birbirini bölen köşegen bir matrisle biter. @fig:snf-opening, tam sayılardan oluşan bir matris için böyle bir indirgemeyi gösteriyor.

::: figure fig:snf-opening {fig=a4-snf-opening width=0.95}
Smith normal biçimine giden yolda tam sayılardan oluşan bir matris. Her çerçeve, kendinden öncekinden tam sayı katsayılı satır ve sütun işlemleriyle elde edilir. İlk çerçeve $A$ matrisidir, ikincide ilk satır ve sütun temizlenmiştir, üçüncüde ikinci satır ve sütun temizlenmiştir, sonuncu ise $\operatorname{diag}(1, 2, 12)$ matrisidir ve $1 \mid 2 \mid 12$ olur.
:::

Bu bölüm ortak teoremi, her esas ideal bölgesi $R$ için bir kez ispatlar. Bölüm 8 dili verdi. $R$ üzerinde sonlu üreteçli bir $M$ modülü bir $R^n / K$ bölümüdür ve $K$, bir sunum matrisinin sütunları tarafından gerilir. Satır ve sütun işlemleri matrisi değiştirir ama modülü korur. Bir esas ideal bölgesi üzerinde bu işlemler matrisi $d_1 \mid d_2 \mid \dots \mid d_r$ olan $\operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$ biçimine getirir. O zaman
$$ M \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} , $$
olur ve tersinir olmayan $d_i$ elemanları ile $n - r$ sayısı $M$ tarafından belirlenir. Bu, bir esas ideal bölgesi üzerinde sonlu üreteçli modüller için yapı teoremidir. $R = \mathbb{Z}$ için bu, A3'teki değişmeli gruplar için yapı teoremidir. $R = F[x]$ ve bir operatörün $V_T$ modülü için ise Bölüm 10'un göstereceği gibi A2'deki rasyonel ve Jordan biçimlerini verir.

Bölüm önce $R^n$ içindeki bir alt modülün serbest olduğunu ispatlar. Sonra Smith normal biçimini yeni bir adımla, yani kalanlı bölmenin işe yaramadığı yerde çalışan Bézout adımıyla ispatlar. $R^n$ ve bir alt modül için birbirine uyan tabanlar bulur, yapı teoremini iki biçimde ve tekliğini ispatlar. Burulma, devirli modüller ve değişmeli gruplar için sonuçlarla biter. Bir Go paketi, taban değişiminin $P$ ve $Q$ matrisleriyle birlikte Smith normal biçimini $\mathbb{Z}$ ve $\mathbb{Q}[x]$ üzerinde hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- A2 ve A3'teki Smith biçimlerinin neden tek bir teoremin iki durumu olduğunu açıklamak;
- bir esas ideal bölgesi üzerinde $R^n$ içindeki bir alt modülün serbest olduğunu ve rankının en çok $n$ olduğunu ispatlamak;
- bir esas ideal bölgesi üzerindeki bir matrisi, kalanlı bölmenin işe yaramadığı yerlerde Bézout adımlarıyla Smith normal biçimine indirgemek;
- Smith normal biçimini minörlerin en büyük ortak bölenlerinden hesaplamak ve bunu bir indirgemeyi kontrol etmek için kullanmak;
- $R^n$ içindeki bir alt modül için uyumlu tabanlar bulmak;
- bir esas ideal bölgesi üzerinde sonlu üreteçli bir modülü değişmez çarpanlar biçiminde ve elemanter bölenler biçiminde yazmak ve ikisi arasında geçiş yapmak;
- rankın, değişmez çarpanların ve elemanter bölenlerin modül tarafından belirlendiğini ispatlamak;
- sonlu üreteçli bir modülün serbest, burulma ya da devirli olup olmadığına karar vermek;
- verilen bir mertebedeki değişmeli grupları listelemek ve $\mathbb{Z}^2$ içindeki sonlu indeksli alt grupları saymak.

## Ön koşullar

Bölüm 4'ten [[principal-ideal-domain|esas ideal bölgeleri]], [[euclidean-domain|Öklid bölgeleri]], bir esas ideal bölgesinde en büyük ortak bölenler ve Bézout özdeşliği (@prop:ufd-pid-bezout) ile tek türlü çarpanlama (@thm:ufd-pid-ufd) gerekir. Bölüm 7'den halkalar için [[ring-chinese-remainder|Çin kalan teoremi]] (@thm:rcrt-crt) gerekir. Bölüm 8'den [[module|modüller]], [[quotient-module|bölüm modülleri]], [[module-direct-sum|direkt toplamlar]], [[free-module|serbest modüller]] ve bunların [[module-rank|rankı]], [[torsion-element|burulma elemanları]] ile burulma alt modülü ve [[module-presentation|sunum matrisleri]] gerekir. A2, Bölüm 7'den $F[x]$ üzerindeki [[smith-form|Smith biçimi]], A3, Bölüm 8'den ise [[integer-smith-form|tam sayılar üzerinde Smith biçimi]] ve bir değişmeli grubun [[abelian-invariant-factors|değişmez çarpanları]] gerekir.
