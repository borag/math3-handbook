---
title: Düzgün yakınsaklık, normlu uzaylar ve C(K)
source: content/N3-real-analysis/07-normed-spaces/index.md
source_hash: "4121aaff"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1 gerçek fonksiyonların düzgün yakınsaklığını inceledi ve Bölüm 1 bunu, düzgün uzaklıkla donatılmış sınırlı fonksiyonlar uzayı $B(X)$ içindeki yakınsaklığa dönüştürdü. Bu bölüm bu bakışı daha ileri götürür. Bir fonksiyon dizisi tek bir uzayın noktalarından oluşan bir diziye dönüşür ve fonksiyonlar hakkındaki bir soru bu uzay hakkında bir soruya dönüşür. @fig:nsp-opening içinde $f_n$ fonksiyonlarının grafikleri $f$ grafiğinin çevresindeki bir banda girer, $f_n$ noktaları da $f$ noktasının çevresindeki bir yuvara girer.

::: figure fig:nsp-opening {fig=n3-nsp-opening width=1}
Düzgün yakınsaklığa iki bakış. Solda $f_4$ ve $f_8$ grafikleri, $f$ grafiğinin çevresindeki yarı genişliği $\varepsilon$ olan bandın içinde kalır. Sağda fonksiyonlar $C[0, 1]$ uzayının noktalarıdır ve $n \ge 4$ için $f_n$ noktaları, $f$ çevresindeki yarıçapı $\varepsilon$ olan yuvarın içinde kalır.
:::

Önceki bölümlerdeki fonksiyon ve dizi uzaylarında bir metrikten fazlası vardır. Bunlar vektör uzaylarıdır ve uzaklıkları, toplamlar ve katlar altında düzgün davranan bir uzunluktan, yani normdan gelir. Böyle bir uzaya normlu uzay, tam bir normlu uzaya da Banach uzayı denir. Kompakt bir metrik uzay üzerindeki sürekli fonksiyonların $C(K)$ uzayı bir Banach uzayıdır, $\ell^1$, $\ell^2$ ve $\ell^\infty$ de öyledir.

Tamlık, seriler için bir test verir: bir Banach uzayında, normlarının toplamı sonlu olan her seri yakınsar. Weierstrass M-testi bu testin $B(X)$ uzayındaki hâlidir. İntegral ve türev, normlu uzaylar arasındaki doğrusal dönüşümlerdir ve bölüm hangi doğrusal dönüşümlerin sürekli olduğunu sorar. Cevap, sınırlı dönüşümlerdir. İntegral bunlardan biridir, türev değildir. Bölüm, tüm normların denk olduğu ve kapalı birim yuvarın kompakt olduğu sonlu boyutlu uzaylarla sona erer. Riesz'in bir lemması, kapalı birim yuvarın başka hiçbir normlu uzayda kompakt olmadığını gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir normun aksiyomlarını kontrol etmek, $\ell^p$, $B(X)$ ve $C(K)$ içindeki dizilerin ve fonksiyonların normlarını hesaplamak;
- bir dönüşüm dizisinin düzgün yakınsayıp yakınsamadığına karar vermek ve bir limitin sürekli olduğunu göstermek için düzgün yakınsaklığı kullanmak;
- bir normlu uzayın tam olduğunu ispatlamak ya da limiti olmayan bir Cauchy dizisi bulmak;
- M-testini kullanmak, integralin ve türevin altında limite geçmek;
- bir integral operatörü gibi bir doğrusal dönüşümün operatör normunu hesaplamak ya da onun için bir üst sınır bulmak ve bir doğrusal dönüşümün sınırlı olmadığını göstermek;
- sonlu boyutta normların denkliğini, sonsuz boyutta Riesz lemmasını kullanmak;
- bir sup normunu, sertifikalı bir hata sınırıyla bir programla hesaplamak.

## Ön koşullar

Bölüm 1'den $\ell^1$, $\ell^2$, $\ell^\infty$ ve $B(X)$ uzaylarına ihtiyacınız var (@def:ms-sequence-spaces, @thm:ms-uniform-distance). Bölüm 3'ten tam uzaylara ve $B(X)$ uzayının tamlığına ihtiyacınız var (@def:cmpl-complete, @prop:cmpl-cauchy-bounded, @thm:cmpl-closed-subspace, @thm:cmpl-bounded-functions). Bölüm 4 ve 5'ten kompakt kümelere, uç değer teoremine ve düzgün sürekliliğe ihtiyacınız var (@def:cpt-compact, @thm:cpt-heine-borel, @thm:mcont-extreme-value, @thm:mcont-heine-cantor). N1'den gerçek fonksiyonların düzgün yakınsaklığına ve Riemann integraline ihtiyacınız var (@def:uniform-convergence, @thm:uniform-limit-continuous, @thm:uniform-limit-derivative, @thm:riemann-criterion).
