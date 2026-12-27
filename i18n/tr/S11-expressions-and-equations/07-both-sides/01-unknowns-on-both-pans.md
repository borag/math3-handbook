---
title: İki kefede de bilinmeyenler
source: content/S11-expressions-and-equations/07-both-sides/01-unknowns-on-both-pans.md
source_hash: "43e5c7f0"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

@fig:bot-opening içindeki teraziyle Mia'nın bulmacasını çözelim. Bir torbadaki bilye sayısına $x$ deyin. Sol kefede $3x + 4$, sağ kefede $x + 10$ bilye vardır. Kefeler dengededir, bu yüzden denklem şudur:

$$
3x + 4 = x + 10.
$$

Bilinmeyen denklemin iki tarafında da var. Ters işlemleri tek tek uygulayamayız, çünkü $x$ değiştiğinde sağ taraf da değişir. Ama iki kefeden de aynı şeyi aldığımızda dengedeki terazi dengede kalır. Bu yüzden @fig:bot-take-x içindeki gibi her kefeden bir torba alırız.

::: figure fig:bot-take-x {fig=s11-bot-take-x width=1.0}
Her kefeden bir torba alın. (a)'da üzeri çizili torbalar alınır. (b)'de sol kefede $2x + 4$, sağ kefede $10$ vardır ve terazi hâlâ dengededir.
:::

Artık torbalar yalnızca sol kefededir. $2x + 4 = 10$ denklemi, Bölüm 6'daki türden bir denklemdir. @fig:bot-take-units içindeki gibi her kefeden 4 bilye alırız.

::: figure fig:bot-take-units {fig=s11-bot-take-units width=1.0}
Her kefeden 4 bilye alın. (a)'da üzeri çizili kareler alınır. (b)'de iki torba 6 bilyeyi dengeler, yani $2x = 6$.
:::

İki torba 6 bilyeyi dengeler, bu yüzden bir torba bunların yarısını dengeler. @fig:bot-halve içindeki gibi iki kefedekileri de yarıya indirin.

::: figure fig:bot-halve {fig=s11-bot-halve width=1.0}
Her kefedekilerin yarısı bırakılır. Bir torba 3 bilyeyi dengeler, yani $x = 3$.
:::

Demek ki her torbada 3 bilye var. Cevabı başlangıçtaki teraziyle kontrol ederiz. $x = 3$ için sol kefede $3 \cdot 3 + 4 = 13$ bilye, sağ kefede $3 + 10 = 13$ bilye olur. Kefeler dengededir. Başka bir sayıda terazi eğilir. @fig:bot-check, $x = 2$ ve $x = 3$ için kefeleri gösterir.

::: figure fig:bot-check {fig=s11-bot-check width=1.0}
Her torba, içindeki bilyelerle gösterilmiştir. (a)'da bir torbada 2 bilye vardır: kefelerde 10 ve 12 bilye vardır ve terazi eğilir. (b)'de bir torbada 3 bilye vardır: iki kefede de 13 bilye vardır ve terazi dengededir.
:::

## Terazi yöntemi

Terazideki her hamleyi bir sembol satırı olarak yazarız. Hamlenin adı sağdadır.

$$
\begin{aligned} 3x + 4 &= x + 10 && \text{ilk denklem} \\ 2x + 4 &= 10 && \text{iki taraftan da } x \text{ çıkarın} \\ 2x &= 6 && \text{iki taraftan da 4 çıkarın} \\ x &= 3 && \text{iki tarafı da 2'ye bölün} \end{aligned}
$$

Her hamle, Bölüm 5'teki bir hamledir ve iki tarafa da uygulanır. İki tarafa da yapılan bir hamle, denklemi aynı [[solution-set|çözüm kümesine]] sahip bir [[equivalent-equations|denk denkleme]] dönüştürür. Böylece son satır, ilk satırdaki denklemin çözümünü verir.

İlk hamle yenidir. Bölüm 5'te bir sayı ekliyor ya da çıkarıyorduk. Burada ise değerini bilmediğimiz $x$ [[term|terimini]] çıkarıyoruz. Bu da güvenlidir. Her $x$ sayısı için iki taraf da aynı miktarı kaybeder. Böylece doğru bir denklem doğru, yanlış bir denklem de yanlış kalır.

::: algorithm alg:bot-balance (Terazi yöntemi)
Bilinmeyenin iki tarafta da olduğu bir denklemi çözmek için:

1. $x$'in katsayısının küçük olduğu tarafı bulun. O taraftaki $x$'li terimi iki taraftan da çıkarın.
2. Bilinmeyenlerin yanındaki birimleri iki taraftan da çıkarın ya da iki tarafa da ekleyin.
3. İki tarafı da $x$'in katsayısına bölün.
4. Kontrol: bulduğunuz cevabı ilk denklemin her iki tarafında da yerine koyun.
:::

Katsayısı küçük olan $x$'li terimi çıkarırız. Böylece $x$ yalnızca bir tarafta kalır ve katsayısı sıfırdan büyük olur.

::: example ex:bot-five-two (Beş torbaya karşı iki torba)
$5x + 1 = 2x + 7$ denklemini çözün.

Adım 1. $x$'in katsayısı sağ tarafta daha küçüktür. İki taraftan da $2x$ çıkarın: $3x + 1 = 7$.

Adım 2. İki taraftan da 1 çıkarın: $3x = 6$.

Adım 3. İki tarafı da 3'e bölün: $x = 2$.

Adım 4. Kontrol: $5 \cdot 2 + 1 = 11$ ve $2 \cdot 2 + 7 = 11$. İki taraf da 11'dir, bu yüzden $x = 2$ çözümdür.
:::

Bilinmeyenler sağ tarafta da kalabilir. Bu sorun değildir: $6 = 2x$ denklemi, $2x = 6$ denklemiyle aynı şeyi söyler.

::: example ex:bot-right-side (Bilinmeyenler sağ tarafta kalıyor)
$x + 9 = 4x$ denklemini çözün.

Adım 1. $x$'in katsayısı sol tarafta daha küçüktür. İki taraftan da $x$ çıkarın: $9 = 3x$.

Adım 2. $3x$'in yanında birim yok, bu yüzden çıkarılacak bir şey yok.

Adım 3. İki tarafı da 3'e bölün: $3 = x$, yani $x = 3$.

Adım 4. Kontrol: $3 + 9 = 12$ ve $4 \cdot 3 = 12$.
:::

Şu örnek, terazinin nerede işe yaramadığını gösterir. $x + 5 = x + 2$ denkleminde iki taraftan da $x$ çıkarın. $5 = 2$ elde edersiniz ve bu yanlıştır. Hiçbir sayı bunu doğru yapmaz, bu yüzden ilk denklemin çözümü yoktur. Bölüm 12 bu tür denklemler hakkındadır.

::: pitfall pit:bot-one-pan (Yalnızca bir kefede hamle)
Bir öğrenci $3x + 4 = x + 10$ yazar, ardından $2x + 4 = x + 10$ yazar. $x$ yalnızca sol kefeden alınmıştır, bu yüzden terazi eğilir. Yeni denklemin çözümü $6$'dır ve $6$, ilk denklemin çözümü değildir. Her hamleyi “iki taraftan da” sözcükleriyle sesli söyleyin.
:::

::: check chk:bot-pans
1. $4x + 2 = x + 11$ denklemini terazi yöntemiyle çözün.
2. $2x + 10 = 7x$ denklemini çözün.
3. Ali $6x + 1 = 2x + 9$ yazdı ve ardından $4x + 1 = 9$ yazdı. Ali hangi hamleyi yaptı?
4. $x = 5$, $3x - 1 = 2x + 4$ denkleminin bir çözümü müdür? Yerine koyarak kontrol edin.
:::
