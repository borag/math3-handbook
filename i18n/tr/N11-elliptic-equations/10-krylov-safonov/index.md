---
title: "Diverjans dışı denklemler ve Krylov-Safonov teoremi"
source: content/N11-elliptic-equations/10-krylov-safonov/index.md
source_hash: "64a4ac06"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir tüccar ile bir krupiye bir oyun oynuyor. Tüccar her saniyede düzlemdeki bir noktayı rastgele bir adımla hareket ettirir, krupiye ise adımın her yönde ne kadar geniş olacağını seçer. Hiçbir yön bir birimden az, hiçbiri de beş birimden çok varyans almadığı sürece, her yerde yeniden, istediği kurala göre seçebilir. Nokta bir odanın ortasından başlar. Odadan doğu kapısından çıkma olasılığı nedir?

Bu olasılık, $x$ başlangıç noktasının bir fonksiyonu olarak $u(x)$, $\sum_{i,j} a_{ij} \, \partial_{ij} u = 0$ denklemini çözer. $A(x)$ matrisi krupiyenin seçimidir. Sürekli olduğunu söyleyen hiçbir şey yoktur. Yine de birbirine yakın iki başlangıç noktasının şansları neredeyse aynıdır ve bunun sınırı krupiyeye bağlı değildir. Bu, Krylov ve Safonov teoremidir ve bu bölümün hedefidir.

::: figure fig:eks-opening {fig=n11-eks-opening width=0.95}
Boyut $3$'te, tek bir noktada sıçraması olan bir matris. (a) $A : D^2 u = 0$'ın birim yuvarda, sınırda $0$ değerini alan iki çözümü, bir çap boyunca: $u = 0$ ve $u = |x|^{0.6} - 1$. (b) $0$'dan geçen bir düzlemde $A = I + 4 \, \frac{x \otimes x}{|x|^2}$ matrisi. Her elipsin eksenleri özdeğerlerin kökleriyle orantılıdır: ışın boyunca $\sqrt5$, ona dik yönde $1$.
:::

Bölüm 3, 4 ve 9'un denklemleri diverjans biçimindedir. Orada bir test fonksiyonuyla çarpılır ve kısmi integrasyon yapılır. Burada bu olanaklı değildir ve bir çözümü ölçmenin başka bir yoluna ihtiyacımız vardır. Bu yol geometriktir. $u$'nun grafiğinin üzerine yukarıdan düzlemler koyun ve bunların nerede değdiğine bakın. Bu düzlemlerin eğimleri bir yuvarı doldurur ve bu yuvarın hacmi, denklem aracılığıyla $u$'yu sınırlar.

Alexandrov'un bulduğu bu tek fikirden önce $W^{2,n}$'deki fonksiyonlar için bir maksimum ilkesi, sonra Dirichlet probleminin çözümünü, sonra da, Bölüm 7'deki küplerle, Harnack eşitsizliğini elde ederiz. Son parçada bunun $F(D^2 u) = 0$ gibi denklemler için neden önemli olduğunu görürüz ve bilgisayar için maksimum ilkesini koruyan bir şema kurarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- diverjans biçiminde olmayan bir denklemin çözümünün hangi uzayda biricik olduğunu söylemek ve biricik olmadığı bir örnek vermek;
- bir fonksiyonu, temas kümesi ve onun eğimleriyle, $Lu$'nun $L^n$ normuyla sınırlamak;
- sürekli $a_{ij}$'ler ve $p \ge n$ için $Lu = f$'yi $W^{2,p}$'de çözmek;
- bir örtü lemmasıyla tek bir küp üzerindeki bir kestirimden bütün ölçeklere geçmek;
- Harnack eşitsizliğini ve Hölder sürekliliğini, yalnızca $n$, $a_0$ ve $a_1$'e bağlı sabitlerle ispatlamak;
- dokuz noktalı bir şablonun hangi matrisleri ele alabileceğine karar vermek.

## Ön koşullar

Bölüm 1 ve 2'den: yumuşatma (@prop:esb-local-approximation), $|x|$'in kuvvetleri (@prop:esb-powers) ve gömme teoremi (@thm:esm-embedding). Bölüm 5'ten: karşılaştırma ilkesi @cor:emx-comparison ve onun ayrık biçimi @prop:emx-discrete. Bölüm 6'dan: süreklilik yöntemi (@thm:esc-continuity) ve @lem:esc-absorb. Bölüm 7'den: güçlü çözümler, durma küpleri (@lem:ecz-stopping-cubes) ve @thm:ecz-global ile @thm:ecz-solvability kestirimleri. N6'dan: değişken değiştirme (@thm:cvar-change-of-variables), Sard teoremi (@thm:cvar-sard) ve katmanlı pasta formülü (@prop:fub-layer-cake).

$A : D^2 u = \sum_{i,j} a_{ij} \, \partial_{ij} u$ yazarız. $D^2 u$ simetrik olduğundan yalnızca $A$'nın simetrik kısmı önemlidir ve bu bölümde $A$ her zaman simetriktir. $a_0$ ve $a_1$ sınırları @eq:ewk-elliptic koşulundakilerdir: $A(x)$'in bütün özdeğerleri $a_0 > 0$ ile $a_1$ arasındadır. $|E|$, $E$'nin ölçüsüdür ve $\omega_n = |B_1|$'dir. $V$ açık ve $\bar V$, $U$'nun kompakt bir alt kümesiyse $V \Subset U$ yazarız. Her $V \Subset U$ için $W^{2,p}(V)$'de olan fonksiyonlar için $W^{2,p}_{\mathrm{loc}}(U)$ yazarız.
