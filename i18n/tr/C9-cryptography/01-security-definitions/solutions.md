---
title: Çözümler
source: content/C9-cryptography/01-security-definitions/solutions.md
source_hash: "161842a9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:secd-opening
1. $26^5 = 11\,881\,376$ anahtarı vardır. Saldırgan her biri 26 anahtarlı 5 kaydırma şifresini çözer, bu yüzden 130 harf dener.
2. Sayılar 3, 2 ve 1'dir, yerine koymadan sonra da böyledir. Bu yüzden $I = (3 \cdot 2 + 2 \cdot 1 + 0)/(6 \cdot 5) = 8/30 = 0.267$ olur.
3. Evet, tek elemanlı bir $\mathcal{K}$ kümesiyle. Programı okuyan herkes $\mathrm{Dec}$ algoritmasını ve yegâne anahtarı bilir ve her müşterinin her mesajının şifresini çözebilir. Kerckhoffs ilkesine uyan hiçbir güvenlik iddiası onun için geçerli değildir.
:::

::: answer chk:secd-perfect
1. $m = \texttt{AA}$, $m' = \texttt{AB}$ ve $c = \texttt{XX}$ alın. Olasılıklar $1/26$ ve 0'dır.
2. Hayır. 255 anahtarı ve 256 mesajı vardır, bu da @thm:secd-shannon içindeki madde 1 ile çelişir. $c$'yi gören saldırgan $m \ne c$ olduğunu bilir.
3. @thm:secd-shannon gereğince en az 7 anahtar gerekir. $\mathbb{Z}/7$ üzerindeki tek kullanımlık anahtarda 7 anahtar vardır.
:::

::: answer chk:secd-games
1. $p_0 = p_1 = 1$, $\Pr[b' = b] = 1/2$ ve avantaj 0'dır.
2. @eq:secd-two-forms gereğince $\Pr[b' = b] = 1/2 + (0.3 - 0.7)/2 = 0.3$ ve avantaj $0.2$'dir. Saldırgan 0 ve 1 cevaplarını birbiriyle değiştirir.
3. $m_0 = \texttt{AA}$ ve $m_1 = \texttt{AB}$ gönderir ve $c$'nin iki harfi eşitse 0 cevabını verir. Bir kaydırma eşit harfleri eşit, farklı harfleri farklı bırakır, bu yüzden saldırgan her zaman kazanır.
:::

::: answer chk:secd-distinguish
1. $\Delta(X, Y) = \frac12(3 \cdot \frac1{12} + \frac14) = \frac14$. En iyi ayırt edicilerden biri yalnızca 4 değerinde 1 döndürür.
2. Gerçek uzaklık $0.256150$'dir. Hibrit sınır bir üst sınırdır ve ona ulaşılması gerekmez.
3. Tek bir kopya için avantajı $2^{-20}/2^{10} = 2^{-30}$ olan ve ayrıca $2^{10} - 1$ örnek çeken bir ayırt edici.
:::

::: answer chk:secd-efficient
1. Verimli değildir, çünkü $\log_2 \lambda$ her sabit üssü aşar. Aynı nedenle tersi, $\log_2 \lambda \ge c$ olur olmaz $\lambda^{-c}$'nin altındadır, bu yüzden ihmal edilebilirdir.
2. Hayır. $c = 6$ için $\lambda^{-6}$ sınırı 2'nin 1'den büyük bütün kuvvetlerinde sağlanmaz, bu yüzden bir $\lambda_0$ yoktur.
3. Bir adım bir harf yazar, bu yüzden verimli $\mathrm{Enc}$ ve $\mathcal{A}$ algoritmaları yalnızca polinom uzunlukta kelimeler okuyabilir ve yazabilir.
:::

::: answer chk:secd-reductions
1. Süresi $t$ olan her saldırganın $\mathsf{G}$ içindeki avantajı en çok $100 \cdot 2^{-60}$'tır, bu da $2^{-53}$'ün altındadır.
2. $\mathcal{B}$, $m$'yi kendisi çekmiştir, bu yüzden $m$'yi bilir. $\mathsf{G}'$ oyunu $\mathcal{B}$'den yalnızca $b$ bitini ve anahtarı gizler. $\mathcal{A}$ için önemli olan, doğru dağılıma sahip bir şifreli metin görmesidir.
3. Hayır, yönü yanlıştır. Çarpanlara ayırma kolay olduğunda bir saldırı verir. Bir güvenlik ispatı, şemayı kıran herkesin çarpanlara ayırabildiğini göstermelidir.
:::

::: answer chk:secd-game-hopping
1. $q(q-1)/2^{65}$ verir, bu da yaklaşık $1/2$'dir. Bunun pek yararı yoktur, çünkü o zaman iki oyun yarım kadar farklı olabilir.
2. Fark en çok $2^{-80} + 0 + 2^{-80} + 2^{-79} = 2^{-78}$'dir.
3. 100 katına çıkar. $\delta$'nın karesi alındığında $\log(1/\delta)$ iki katına çıkar, çalıştırma sayısı da öyle.
:::

::: answer chk:secd-link-d12
1. Tek kullanımlık anahtarda her $(m, c)$ ikilisinin bir anahtarı vardır. Cevap iki dünyada da her $m_0$ için evettir, bu yüzden hiçbir şey söylemez. Argüman, anahtarlardan daha fazla mesaj gerektirir.
2. NP-zorluk, şifreyi neredeyse bütün anahtarlar için kıran ve birkaç anahtarda başarısız olan bir algoritmaya izin verir. O zaman rastgele bir anahtarı olan bir kullanıcı güvende değildir.
3. Evet cevabının sertifikasıdır. Test $\mathrm{Dec}(k, c)$'yi hesaplar ve onu $m$ ile karşılaştırır.
:::

## Alıştırmalar

::: solution exr:secd-shift
E'yi L'ye gönderen kaydırma 7'dir ve 7 geri gitmek MEETMEATTHEGATEATNOON verir, bu da MEET ME AT THE GATE AT NOON demektir. E'yi A'ya gönderen kaydırma 22'dir ve 22 geri gitmek XPPEXP ile başlar, bu da İngilizce bir metin değildir. Demek ki anahtar 7, yani H harfidir.
:::

::: solution exr:secd-two-time
1. $c_1 c_2^{-1} = m_1 k (m_2 k)^{-1} = m_1 k k^{-1} m_2^{-1} = m_1 m_2^{-1}$.
2. $k = m_1 \oplus c_1 = 00111 \oplus 01101 = 01010$ ve $m_2 = c_2 \oplus k = 11100 \oplus 01010 = 10110$. Kontrol olarak $c_1 \oplus c_2 = 10001 = m_1 \oplus m_2$.
3. Teorem, bir anahtar altındaki bir mesajdan söz eder. İki mesaj birlikte $G \times G$'nin bir mesajıdır. Bu kümenin $\lvert G \rvert^2$ elemanı vardır ve yalnızca $\lvert G \rvert$ anahtar vardır, bu yüzden $\lvert G \rvert > 1$ için @thm:secd-shannon mükemmel gizliliği olanaksız kılar.
:::

::: solution exr:secd-negligible-six
Fonksiyon 1, 3 ve 4 ihmal edilebilirdir. Bir $2^{-g(\lambda)}$ fonksiyonu için @eq:secd-negligible koşulu, bütün büyük $\lambda$ değerleri için $g(\lambda) \ge c \log_2 \lambda$ olmasıdır.

1. Burada $g = \lambda/100$'dür ve $\log_2 \lambda$'nın her katını aşar.
2. $c = 101$ için sağlanmaz.
3. Burada $g = \sqrt\lambda - 50 \log_2 \lambda$'dır ve $\sqrt\lambda$, her $c$ için $(50 + c) \log_2 \lambda$'yı aşar.
4. Burada $g = (\log_2 \lambda)^2$'dir ve $\log_2 \lambda \ge c$ eşitsizliği $\lambda \ge 2^c$ için geçerlidir.
5. Bu $\lambda^{-10}$'dur ve $c = 11$ için koşul sağlanmaz.
6. $c = 4$ için bütün tek $\lambda > 1$ değerlerinde sağlanmaz. Çift $\lambda$ değerlerinin yararı olmaz, çünkü koşul bütün büyük $\lambda$ değerlerinden söz eder.
:::

::: solution exr:secd-two-forms
Toplam olasılık kuralı ve $\Pr[b = 0] = \Pr[b = 1] = \frac12$ gereğince şu geçerlidir:
$$ \Pr[b' = b] = \tfrac12 \Pr[b' = 0 \mid b = 0] + \tfrac12 \Pr[b' = 1 \mid b = 1] = \tfrac12 (1 - p_0) + \tfrac12 p_1 . $$
$\frac12$ çıkarın ve mutlak değer alın. Hilesiz bit, iki $\frac12$ ağırlığını verir. $\Pr[b = 1] = 0.9$ ise her zaman 1 cevabını veren saldırgan için $p_0 = p_1 = 1$'dir ve bu saldırgan hiçbir şey öğrenmediği hâlde $0.9$ olasılıkla haklı çıkar.
:::

::: solution exr:secd-tv-map
$\mathcal{D}$, $f(X)$ ile $f(Y)$ arasında en iyi bir ayırt edici olsun; böyle bir ayırt edici @prop:secd-tv-optimal gereğince vardır. $\mathcal{D}'(x) = \mathcal{D}(f(x))$ algoritması $X$ ile $Y$ arasında bir ayırt edicidir, çünkü $f$'nin rastgele seçimleri girdiden bağımsızdır. Avantajı $\mathcal{D}$'nin avantajıdır. Bu yüzden $\Delta(f(X), f(Y)) = \mathrm{Adv}(\mathcal{D}) = \mathrm{Adv}(\mathcal{D}') \le \Delta(X, Y)$ olur.

$f$ birebirse ve rastgele seçim yapmıyorsa, $T$'den $S$'ye bir $g$ dönüşümü için bütün $x$ değerlerinde $g(f(x)) = x$ olur. $g$ için eşitsizlik $\Delta(X, Y) \le \Delta(f(X), f(Y))$ verir, bu yüzden eşitlik geçerlidir. Örnek için her zaman $X = 0$ ve $Y = 1$ olsun ve $f$ sabit olsun.
:::

::: solution exr:secd-negligible-rules
1. $c$ verilmiş olsun. $\lambda_0 \ge 2$'yi, $\nu$ ve $\nu'$ fonksiyonları $\lambda_0$'dan itibaren en çok $\lambda^{-(c+1)}$ olacak şekilde seçin. O zaman $\nu(\lambda) + \nu'(\lambda) \le 2\lambda^{-(c+1)} \le \lambda^{-c}$ olur, çünkü $\lambda \ge 2$'dir. $\mu \le \nu$ için $\nu$'nün $\lambda_0$ değeri iş görür.
2. Öyle pozitif $C$ ve $d$ tam sayıları vardır ki bütün $\lambda \ge 1$ için $p(\lambda) \le C\lambda^d$ olur: $d$'yi en az derece kadar, $C$'yi en az katsayıların mutlak değerlerinin toplamı kadar alın. $\lambda_0 \ge C$'yi, $\lambda_0$'dan itibaren $\nu(\lambda) \le \lambda^{-(c + d + 1)}$ olacak şekilde seçin. O zaman $p(\lambda)\nu(\lambda) \le C\lambda^{-c-1} \le \lambda^{-c}$ olur.
3. Toplamın en çok $p(\lambda)$ terimi vardır ve her terim en çok $\nu(\lambda)$'dır. Bu yüzden toplam en çok $p(\lambda)\nu(\lambda)$'dır. Kural 2 ve kural 1'in ikinci kısmı, kural 2'nin $\lambda_0$ değeriyle ispatı bitirir.
:::

::: solution exr:secd-five-messages
1. $m = 0$, $m' = 1$ ve $c = 4$ alın. 0 mesajı 4 anahtarını gerektirir, bu anahtar yoktur, bu yüzden olasılığı 0'dır. 1 mesajı 3 anahtarını gerektirir, bu yüzden olasılığı $1/4$'tür.
2. $m$'nin şifreli metni, $m + 4$ dışındaki dört eleman üzerinde düzgün dağılır. $m \ne m'$ için iki dağılım yalnızca $m + 4$ ve $m' + 4$'te, her birinde $1/4$ kadar farklıdır. Bu yüzden uzaklıkları $\frac12(\frac14 + \frac14) = \frac14$'dir. $m = m'$ için uzaklık 0'dır. @prop:secd-tv-optimal gereğince iki dünyanın en iyi farkı $1/4$'tür ve @prop:secd-two-forms gereğince en iyi avantaj $1/8$'dir. $m_0$ ve $m_1$'i rastgele seçen bir saldırgan bu tür değerlerin bir ortalamasını elde eder, bu yüzden daha iyisini yapamaz.
:::

::: solution exr:secd-difference
$A$ ve $B$'yi $F$'ye göre ayırın. $\Pr[A \setminus F] = \Pr[B \setminus F]$ olduğu için şu geçerlidir:
$$ \Pr[A] - \Pr[B] = \Pr[A \cap F] - \Pr[B \cap F] . $$
Sağdaki iki terim de 0 ile $\Pr[F]$ arasındadır, bu yüzden farkları $-\Pr[F]$ ile $\Pr[F]$ arasındadır. Örnek için hilesiz bir madenî para atın, $A = F$ tura gelmesi olayı olsun ve $B$ boş olsun. O zaman $A \setminus F$ ve $B \setminus F$ boştur ve $\lvert \Pr[A] - \Pr[B] \rvert = \frac12 = \Pr[F]$ olur.
:::

::: solution exr:secd-vigenere-game
1. $n \le t$ için şifre, anahtarın ilk $n$ harfini mesajla toplar. Bu harfler $(\mathbb{Z}/26)^n$ grubu üzerinde düzgün dağılır. Demek ki şifre, mesaj üzerinde bu grubun tek kullanımlık anahtarıdır ve @thm:secd-one-time-pad, @prop:secd-perfect-forms içindeki biçim 3'ü verir. Anahtarın diğer harfleri kullanılmaz.
2. Mesajın 1 ve $t + 1$ numaralı harfleri aynı anahtar harfiyle kayar. Saldırgan, ikisi de $t + 1$ harfli olan $m_0 = \texttt{A} \cdots \texttt{AA}$ ve $m_1 = \texttt{A} \cdots \texttt{AB}$ mesajlarını gönderir. $c$'nin ilk ve son harfi eşitse 0, değilse 1 cevabını verir. Her zaman haklı çıkar.
:::

::: solution exr:secd-runs
1. $128 \log 2/(2 \cdot 0.0001) = 443614.2$, yani 443 615 çalıştırma. $40 \log 2/(2 \cdot 0.0025) = 5545.2$, yani 5546 çalıştırma.
2. $n$ çalıştırmanın hepsi $(1 - \varepsilon)^n \le e^{-\varepsilon n}$ olasılıkla başarısız olur ve bu, $n \ge \log(1/\delta)/\varepsilon$ için en çok $\delta$'dır. Verilen sayılar için $40 \log 2/0.1 = 277.3$'tür, bu yüzden 1387 yerine 278 çalıştırma yeter.
3. Aramada bir başarı işi bitirir ve test bunu gösterir. Oylamada hiçbir cevap tek başına kontrol edilemez. Doğru cevapların fazlası yaklaşık $2\varepsilon n$'dir ve bu, büyüklüğü $\sqrt n$ olan rastgele değişimden büyük olmalıdır. Bunun için $n$'nin $1/\varepsilon^2$ büyüklüğünde olması gerekir.
:::

::: solution exr:secd-shannon-second
$N = \lvert \mathcal{K} \rvert = \lvert \mathcal{M} \rvert = \lvert \mathcal{Y} \rvert$ olsun. @thm:secd-shannon sonrasında, $\lvert \mathcal{M} \rvert = \lvert \mathcal{Y} \rvert$ olduğunda $\mathrm{Enc}$'in rastgele seçim kullanmadığını gördük.

Anahtar düzgün dağılsın ve her $(m, c)$ ikilisinin tek bir anahtarı olsun. O zaman bütün $m$ ve $c$ için $\Pr[\mathrm{Enc}(K, m) = c] = 1/N$ olur ve @prop:secd-perfect-forms içindeki biçim 3 geçerlidir.

Şimdi şifre mükemmel gizliliğe sahip olsun. Sabit tutulan bir anahtar için $m \mapsto \mathrm{Enc}(k, m)$ dönüşümü doğruluk gereğince birebirdir, bu yüzden $\mathcal{M}$'den $\mathcal{Y}$'ye birebir örtendir. $c \in \mathcal{Y}$'yi sabit tutalım. Her anahtar altında bir mesaj $c$'ye gider ve @def:secd-cipher gereğince her anahtarın olasılığı pozitiftir. Bu yüzden $\Pr[\mathrm{Enc}(K, m) = c] > 0$ eşitsizliği en az bir $m$ için, biçim 3 gereğince de her $m$ için geçerlidir. Her $m$ için $\mathrm{Enc}(k_m, m) = c$ olan bir $k_m$ anahtarı seçin. Madde 1'in ispatı gereğince $k_m$ anahtarları birbirinden farklıdır. Bunlardan $N$ tane vardır, bu yüzden her anahtar bir $k_m$'dir. Bir $k$ anahtarı $m$'yi $c$'ye gönderiyorsa ve $k = k_{m'}$ ise $m = \mathrm{Dec}(k, c) = m'$ olur. Demek ki $(m, c)$ ikilisinin yegâne anahtarı $k_m$'dir. Bu yüzden $\Pr[K = k_m] = \Pr[\mathrm{Enc}(K, m) = c]$ olur ve biçim 3 gereğince bu sayı bütün $m$ için aynıdır. $N$ anahtarın hepsinin olasılığı aynıdır, bu yüzden anahtar düzgün dağılır.
:::

::: solution exr:secd-indist-equivalence
1. $\mathcal{D}$ verimli bir ayırt edici olsun; $a_X(\lambda) = \Pr[\mathcal{D}(1^\lambda, X_\lambda) = 1]$ yazın, $a_Y$ ve $a_Z$'yi de aynı şekilde tanımlayın. Yansıma: $\lvert a_X - a_X \rvert = 0$. Simetri: $\lvert a_X - a_Y \rvert = \lvert a_Y - a_X \rvert$. Geçişme: aynı $\mathcal{D}$, aynı süreyle, üç ikilinin hepsi için bir ayırt edicidir ve $\lvert a_X - a_Z \rvert \le \lvert a_X - a_Y \rvert + \lvert a_Y - a_Z \rvert$ olur. İki terim de varsayım gereğince ihmal edilebilirdir ve @prop:secd-negligible-rules içindeki kural 1 uygulanır.
2. $\mathcal{D}$, görüntüler için verimli bir ayırt edici olsun. $\mathcal{D}'(1^\lambda, z) = \mathcal{D}(1^\lambda, f(1^\lambda, z))$ olsun. Süresi en çok $f$ ve $\mathcal{D}$ için olan iki polinomun toplamıdır, bu yüzden verimlidir. $X$ ile $Y$ arasındaki avantajı, $\mathcal{D}$'nin görüntüler arasındaki avantajıdır ve ihmal edilebilirdir. Görüntüler polinom uzunlukta kelimelerdir, çünkü $f$'nin daha fazlasını yazacak zamanı yoktur.
3. Her $\lambda$ için @prop:secd-tv-optimal, her $\mathcal{D}$'nin avantajını $\Delta(X_\lambda, Y_\lambda)$ ile sınırlar. @prop:secd-negligible-rules içindeki kural 1 uygulanır.

$\lambda$ adımlık bir zincir için üçgen eşitsizliği $\lambda$ fonksiyonun bir toplamını verir. Her biri ihmal edilebilirdir, ama @pit:secd-common-bound içindeki gibi $\lambda_0$ değerleri adımdan adıma büyüyebilir. Ortak bir sınır gerekir, örneğin rastgele bir adım seçen bir ayırt edici.
:::

::: solution exr:secd-approximate-secrecy
Bir $c$ şifreli metni için $S(c) = \{\mathrm{Dec}(k', c) : k' \in \mathcal{K}\}$ olsun. En çok $\lvert \mathcal{K} \rvert$ elemanı vardır. Bir $u$ mesajını sabit tutalım ve $C = \mathrm{Enc}(K, u)$ olsun. Bir $m$ mesajı için $\mathcal{D}_m$, $m \in S(c)$ ise 1 döndürsün. $\mathrm{Enc}(K, m)$ üzerinde doğruluk gereğince her zaman 1 döndürür. Bu yüzden varsayım $\Pr[m \in S(C)] \ge 1 - \varepsilon$ verir. Bütün $m$ üzerinden toplam şunu verir:
$$ (1 - \varepsilon) \lvert \mathcal{M} \rvert \le \sum_{m \in \mathcal{M}} \Pr[m \in S(C)] = \mathbb{E}\bigl[\lvert S(C) \cap \mathcal{M} \rvert\bigr] \le \lvert \mathcal{K} \rvert . $$
$\lvert \mathcal{K} \rvert = 2^{128}$ ve $\lvert \mathcal{M} \rvert = 2^{256}$ için bu, $\varepsilon \ge 1 - 2^{-128}$ verir. Demek ki en az bir mesaj ikilisi için, süresi sınırlanmamış bir saldırgan neredeyse her zaman haklı çıkar. Küçük bir hata kısa anahtarları kurtarmaz. Bunu yalnızca süreye konan bir sınır yapabilir.
:::

::: solution exr:secd-one-not-two
1. $u \ne v$ mesajlar olsun. $\mathcal{A}$, $(u, u)$ ve $(u, v)$ ikililerini gönderir. $b = 0$ için iki şifreli metin eşittir, çünkü $\mathrm{Enc}$ rastgele seçim kullanmaz. $b = 1$ için doğruluk gereğince farklıdırlar. Bu yüzden $\mathcal{A}$ her zaman haklı çıkar.
2. Bir mesaj için: $\mathcal{A}$ yeni şifreye saldırsın. $\mathcal{B}$ eskisine saldırır. $m_0$ ve $m_1$'i iletir, $c$'yi alır, $j \leftarrow \{0, 1\}$ ve $r \leftarrow \{0, 1\}^\kappa$ çeker, $(c, j, r)$'yi $\mathcal{A}$'ya verir ve onun cevabını döndürür. Yeni şifrede $r_0$ düzgün dağılır ve $k$'den bağımsızdır, $r_1 = r_0 \oplus k$ da öyledir. Bu yüzden $r_j$ düzgün dağılır ve $k$, $m_b$, $j$ ve $c$'den bağımsızdır, $\mathcal{A}$ da doğru dağılımı görür. Demek ki $\mathrm{Adv}(\mathcal{B}) = \mathrm{Adv}(\mathcal{A})$ olur ve kayıp 1'dir. İki mesaj için: $\mathcal{A}$ yine $(u, u)$ ve $(u, v)$ gönderir. $\frac12$ olasılıkla iki $j$ biti farklıdır. O zaman $k = r_0 \oplus r_1$'i hesaplar ve ikinci şifreli metnin şifresini çözer, bu yüzden haklı çıkar. Aksi durumda hilesiz bir madenî parayla cevap verir. $\frac12 + \frac12 \cdot \frac12 = \frac34$ olasılıkla haklı çıkar ve avantajı $\frac14$'dir.
3. Hibritler $(m_0, m_0')$, $(m_1, m_0')$ ve $(m_1, m_1')$ ikililerinin şifrelemeleridir. İlk adım için $\mathcal{B}$, gizli bir $k$ anahtarı altında $m_0$ ya da $m_1$'in bir şifrelemesini alır. Sonra $\mathcal{A}$'ya $m_0'$'nün aynı $k$ altında bir şifrelemesini vermelidir. Bunu kendisi yapamaz ve tek mesajlı oyun da bunu sunmaz. İki adım da bu nedenle başarısız olur.
:::

::: hint exr:secd-unicity
1. Yanlış bir anahtar düzgün dağılan bir kelime verir ve bu kelime $2^{rn}/26^n$ olasılıkla anlamlıdır. Beklenen değer doğrusaldır, bu yüzden anahtarların bağımsızlığı gerekmez.
2. $-1$'i atın ve 2 tabanında logaritma alın: sınır $2^{\log_2 26! - n(\log_2 26 - r)}$'dir ve $-1$ eşitsizliği kesin eşitsizlik yapar. $\log_2 26! = 88.38$ ve $\log_2 26 = 4.700$ ile $n_0 = 88.38/3.200 = 27.6$, yani 28 harf bulursunuz.
3. $n_0 = 168.5$, yani 169 harf. Bu bölümün metninde 541 harf vardır.
4. Tek kullanımlık anahtarda $26^n$ anahtar vardır, bu yüzden $\log_2 26^n - n(\log_2 26 - r) = rn$, $n$ ile birlikte büyür. $r > 0$ için hiçbir uzunluk yetmez. Zayıflık için şuna dikkat edin: yalnızca metinde bulunmayan harflerde farklı olan iki anahtar, şifreli metni aynı kelimeye çözer. 28 harfte birçok harf eksiktir. Bu yüzden kestirim anahtarları değil, metinleri saymalıdır.
:::

::: solution exr:secd-semantic-sampler
1. $\mathcal{A}'(1^\lambda, h)$ simülatörü yeni bir $k'$ anahtarı çeker ve $\mathcal{A}(1^\lambda, \mathrm{Enc}(k', 0^{\ell(\lambda)}), h)$ döndürür. Bir örnekleyici verildiğinde $\mathcal{B}$, $(m, h, y)$ çeker, $m_0 = 0^{\ell(\lambda)}$ ve $m_1 = m$ gönderir, $\mathcal{A}$'yı $c$ ve $h$ üzerinde çalıştırır ve çıktı $y$ ise 1 cevabını verir. @thm:secd-semantic ispatındaki gibi, $p_1$ ve $p_0$ sırasıyla $\mathcal{A}$'nın ve $\mathcal{A}'$'nün başarı olasılıklarıdır ve farkları $2\,\mathrm{Adv}(\mathcal{B})$'dir. İspat, $y$'nin $m$'nin bir fonksiyonu olduğunu hiç kullanmaz.
2. $\mathcal{A}$, tek mesajlı oyunda verimli bir saldırgan olsun. Örnekleyici onun ilk kısmını çalıştırır, bu da $m_0$, $m_1$ ve $\mathcal{A}$'nın $\sigma$ durumunu verir. $b \leftarrow \{0, 1\}$ çeker ve $m = m_b$, $h = (m_0, m_1, \sigma)$ ve $y = b$ döndürür. İpuçlu algoritma, $\mathcal{A}$'nın ikinci kısmı olsun. $\Pr[b' = b]$ olasılıkla başarılı olur. Her $\mathcal{A}'$ yalnızca $b$'den bağımsız olan $h$'yi görür, bu yüzden en çok $\frac12$ olasılıkla başarılı olur. Tanım yalnızca bir farkı sınırlar, bu yüzden $1 - b'$ döndüren algoritmayı da alın. Bu algoritma $1 - \Pr[b' = b]$ olasılıkla başarılı olur. Varsayım, ihmal edilebilir $\nu$ ve $\nu'$ ile $\Pr[b' = b] \le \frac12 + \nu(\lambda)$ ve $1 - \Pr[b' = b] \le \frac12 + \nu'(\lambda)$ verir. Bu yüzden $\mathrm{Adv}(\mathcal{A}) \le \nu + \nu'$ olur.
3. Bir $m$ mesajı için $g(m) = \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k, m)) = f(m)] - \Pr[\mathcal{A}(1^\lambda, \mathrm{Enc}(k', 0^{\ell(\lambda)})) = f(m)]$ olsun. $m$ anahtarlardan bağımsız olduğu için @eq:secd-semantic ifadesi, $m$'nin dağılımı üzerinden $\lvert \mathbb{E}[g(m)] \rvert$'dir. Mutlak değeri en az $\varepsilon$ olan bir ortalama, $\lvert g(m) \rvert \ge \varepsilon$ olan bir değer gerektirir. Bu $m$'yi ve $y = f(m)$'yi alın. O zaman bu $\lambda$ için $m$ ve $y$'ye tavsiye olarak sahip olan bir saldırganın tek mesajlı oyundaki avantajı en az $\varepsilon/2$'dir.
:::

::: solution exr:secd-compute
İçinde $j$ tane bir bulunan bütün kelimelerin olasılığı, iki dağılımın her birinde aynıdır. Bu yüzden iki dağılımın farkı bu kelimeler üzerinde aynı işarete sahiptir ve @eq:secd-tv içindeki toplam $j$ üzerinden alınabilir. Program şu uzaklıkları yazdırır.

| Bit | Uzaklık |
| --- | --- |
| 10 | 0.256150 |
| 100 | 0.685472 |
| 200 | 0.845593 |

Uzaklık 45 bitten itibaren $1/2$'nin üzerindedir.
:::

::: solution exr:secd-lean
```lean
example {G : Type*} [Group G] (m c : G) : ∃! k : G, m * k = c := by
  exact (Group.mulLeft_bijective m).existsUnique c
```
Birebir örten bir dönüşüm her değeri tam olarak bir kez alır ve `Function.Bijective.existsUnique` bunu ifade eder. Aynı ispat, sonlu olsun ya da olmasın, herhangi bir grup üzerindeki tek kullanımlık anahtarı da kapsar. Yalnızca düzgün dağılan anahtar sonlu bir grup gerektirir.
:::
