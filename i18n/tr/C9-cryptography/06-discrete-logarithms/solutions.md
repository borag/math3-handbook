---
title: Çözümler
source: content/C9-cryptography/06-discrete-logarithms/solutions.md
source_hash: "0379ba6f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dlgc-opening
Alice $A = 4^5 \bmod 2039 = 1024$, Bob $B = 4^7 \bmod 2039 = 72$ gönderir. İkisi de $4^{35} \bmod 2039 = 426$ anahtarını elde eder. Şimdi Alice $B$ yerine $E = g^e$ alır, bu yüzden elinde $E^a = g^{ea}$ vardır. Bob $A$'yı değişmemiş olarak alır ve elinde $A^b = g^{ab} = 426$ vardır. Saldırgan $e$'yi bilir ve $A$'yı görür, bu yüzden Alice'in anahtarı olan $A^e = g^{ae}$'yi hesaplar. $e = 789$ için $E = 1332$ ve Alice'in anahtarı $1332^5 \bmod 2039 = 617$ olur. Bob'un anahtarı, $A$ ile $B$ arasındaki dürüst bir değişimin anahtarıdır. Saldırgan onu yalnızca $(A, B)$ için hesaplamalı problemi çözerse öğrenir. Demek ki saldırgan, Alice'in anahtarı altındaki mesajları okuyabilir ve taklit edebilir. Ama iki tarafın elinde farklı anahtarlar vardır; bu yüzden Bob, Alice'in gönderdiklerini okuyamaz ve saldırı belli olur. Gizli kalmak için saldırgan, @prop:dlgc-man-in-the-middle içindeki gibi, $A$'yı da değiştirmelidir.
:::

::: answer chk:dlgc-assumptions
Evet. @ex:dlgc-exchange gereğince $572 = 4^{123}$, $1777 = 4^{456}$ ve $348 = 4^{123 \cdot 456}$ olur. Örnek grubun bütün elemanları karedir, bu yüzden bütün Legendre sembolleri $+1$'dir. $Z$'nin sembolü hiçbir zaman $-1$ olmaz; $X$ ve $Y$'nin sembolleri de hiçbir zaman ikisi birden $-1$ olmaz. Bu yüzden ayırt edicinin koşulu sağlanır ve ayırt edici, bu üçlüde de grubun diğer her üçlüsünde de 1 döndürür. Oradaki avantajı 0'dır.
:::

::: answer chk:dlgc-self-reduction
$u = v = 0$ ve $w = 2$ ile $X' = X^2 = g^{2a}$, $Y' = Y = g^b$ ve $Z' = Z^2 = g^{2ab}$ elde ederiz. Demek ki $x' = 246$, $y' = 456$ ve $z' = 2 \cdot 123 \cdot 456 \bmod 1019 = 112\,176 \bmod 1019 = 86$ olur. Elemanlar $X' = 944$, $Y' = 1777$ ve $Z' = 803$'tür. $x' y' = 246 \cdot 456 \equiv 86 \pmod{1019}$ olduğundan, @eq:dlgc-defect eşitliğinin söylediği gibi sapma $2 \cdot 0 = 0$'dır ve görüntü bir Diffie-Hellman üçlüsüdür.
:::

::: answer chk:dlgc-elgamal
$c_1 = 4 = g^1$ olduğundan üs $r = 1$'dir. O zaman $h^r = 572$ olur ve $2 \cdot 572 = 1144$ olduğundan $m = 1144 \cdot 572^{-1} \bmod 2039 = 2$ olur. $r = 1$ ile herkes şifreyi çözebilir, çünkü $h^r = h$ açıktır. Gönderen, iki $m$ ve $m'$ mesajı için aynı $r$'yi kullanırsa $c_2' c_2^{-1} = m' m^{-1}$ olur. Bu yüzden bir mesajı bilen bir dinleyici ötekini öğrenir ve iki eşit mesaj eşit şifreli metinler verir. @prop:rsac-deterministic gereğince bu, seçilmiş açık metinli oyunu kırar.
:::

::: answer chk:dlgc-cramer-shoup
Test, $v$'yi $u_1^{x_1} u_2^{x_2}$ ile karşılaştırır. $4 u_2 = 1544$ ile doğru değer $1016 \cdot 4^{22} \bmod 2039 = 485$ olur ve $v = 1016$ buna uymaz. $e$ parçası teste girmez, bu yüzden $4 e$'li şifreli metin aynı $v$ ile geçer. İspatta dürüstlük, $(u_1, u_2)$ ikilisinin bir özelliğidir. $(1777, 1544)$ ikilisinde $\log u_2 = 5 \cdot 456 + 1 \ne 5 \log u_1$ olur, bu yüzden birinci şifreli metin dürüst değildir. İkincisi dürüst $(1777, 386)$ ikilisini korur, bu yüzden dürüsttür.
:::

::: answer chk:dlgc-generic
Sınır $(22^2/2 + 1)/1019 = 243/1019 \approx 0.2385$'tir. $q = 1\,048\,889$ için $\sqrt{\pi q/2} \approx 1283.6$ elde ederiz.
:::

::: answer chk:dlgc-index-calculus
$360 = 2^3 \cdot 3^2 \cdot 5$ olduğundan logaritması $3 L_2 + 2 L_3 + L_5 = 4032 + 2556 + 664 = 7252 \equiv 1138 \pmod{2038}$'dir. Logaritmalar $2038 = 2 \cdot 1019$ modülünde tanımlıdır. Çin kalan teoremi gereğince 2038 modülündeki bir değer, ancak ve ancak 2 modülünde ve 1019 modülünde belirlenmişse belirlenmiştir. Bağıntıların rankı 1019 modülünde 4, ama 2 modülünde daha küçükse bazı pariteler serbest kalır ve her serbest parite, 2038 modülünde iki aday bırakır. @ex:dlgc-index-calculus içinde 5, 3 ve 1 pivotları tek sayıdır, bu yüzden rank 2 modülünde de 4'tür.
:::

::: answer chk:dlgc-quantum
Burada $q = 11$ ve $x = 3$'tür. $14 \equiv 1 \cdot 3 \pmod{11}$ olduğundan $(14, 1)$ ikilisi $L$ içindedir, yani bir periyottur ve madde 3, $x = 14 \cdot 1^{-1} \bmod 11 = 3$ verir. $c = 4$ için dual ikilide $d \equiv -4 \cdot 3 = -12 \equiv 10 \pmod{11}$ olur. $4 \cdot 3 = 12 \equiv 1$ olduğundan madde 4, $x \equiv -10 \cdot 4^{-1} = -10 \cdot 3 = -30 \equiv 3 \pmod{11}$ verir.
:::

## Alıştırmalar

::: solution exr:dlgc-exchange
İkili düzende $456 = 2^8 + 2^7 + 2^6 + 2^3$'tür. $i = 0, \ldots, 8$ için $572^{2^i} \bmod 2039$ kareleri şunlardır:
$$ 572, \ 944, \ 93, \ 493, \ 408, \ 1305, \ 460, \ 1583, \ 1997 . $$
$i = 3, 6, 7, 8$ terimlerinin çarpımı $493$, $493 \cdot 460 \bmod 2039 = 451$, sonra $283$, sonra $348$ olarak oluşur. Bu, 8 kare alma ve 3 çarpma, toplam 11 işlem gerektirir.

İkili düzende $123 = 2^6 + 2^5 + 2^4 + 2^3 + 2^1 + 2^0$'dır. $i = 0, \ldots, 6$ için $1777^{2^i} \bmod 2039$ kareleri şunlardır:
$$ 1777, \ 1357, \ 232, \ 810, \ 1581, \ 1786, \ 800 . $$
$i = 0, 1, 3, 4, 5, 6$ terimlerinin çarpımı $1777$, $1291$, $1742$, $1452$, $1703$, $348$ olarak oluşur. Bu, 6 kare alma ve 5 çarpma, yine 11 işlem gerektirir. İki kuvvet de 348 verir.
:::

::: solution exr:dlgc-decrypt
@exr:dlgc-exchange çözümündeki ikinci hesap gereğince kuvvet $s = 1777^{123} \bmod 2039 = 348$'dir. Tersi $1623$'tür, çünkü $348 \cdot 1623 = 564\,804 = 277 \cdot 2039 + 1$. Bunu genişletilmiş Öklid algoritması bulur. Mesaj $930 \cdot 1623 \bmod 2039 = 530$'dur.
:::

::: solution exr:dlgc-parity
@eq:dlgc-legendre-parity gereğince $y$'nin indeksi, ancak ve ancak $y^{1019} \equiv 1 \pmod{2039}$ ise çift sayıdır; $y^{1019} \equiv -1$ ise tek sayıdır. Ardışık kare alma $2^{1019} \equiv 1$, $5^{1019} \equiv 1$ ve $11^{1019} \equiv 2038 = -1$ verir. Demek ki 2 ve 5'in indeksleri çift sayı, 11'in indeksi tek sayıdır. Bu, çift sayı olan $L_2 = 1344$ ve $L_5 = 664$ ile uyumludur. Program 11 için 861 indeksini bulur.
:::

::: solution exr:dlgc-order
$n$, $q$'nun bit sayısı olsun. Ardışık kare alma, $0 \le e < q$ için $y^e$'yi en çok $n - 1$ kare alma ve $n - 1$ başka çarpmayla, yani $O(n)$ grup işlemiyle hesaplar.

1. Yeni saldırgan, $X = g^a$ ve $Y = g^b$ olmak üzere $(\mathbb{G}, q, g, X, Y)$ alır. $\mathcal{A}$'yı $(\mathbb{G}, q, g, X)$ üzerinde çalıştırır, $a'$ elde eder ve $Y^{a'}$ döndürür. $a$ düzgün dağıldığından $X$, $\mathbb{G}$ üzerinde düzgün dağılır; bu yüzden $\mathcal{A}$, kendi oyununun girdi dağılımının aynısını görür ve $\varepsilon = \mathrm{Adv}_{\mathrm{DL}}(\mathcal{A})$ olasılıkla $a' \equiv a$ döndürür. O zaman $Y^{a'} = g^{ab}$ olur. Demek ki avantaj en az $\varepsilon$'dur. Yalnızca $a' \not\equiv a$ ama $b = 0$ olan durumlar kadar daha büyüktür ve bunların zararı yoktur. Ek süre bir kuvvet, yani $O(n)$ grup işlemidir.
2. $\mathcal{D}$ ayırt edicisi $(X, Y, Z)$ alır. $\mathcal{A}$'yı $(\mathbb{G}, q, g, X, Y)$ üzerinde çalıştırır, $Z'$ elde eder ve $Z' = Z$ ise 1 döndürür. Gerçek dünyada $(X, Y)$'nin dağılımı hesaplamalı oyundaki dağılımdır ve $Z = g^{ab}$ olur; bu yüzden $\mathcal{D}$, ancak ve ancak $\mathcal{A}$ haklıysa 1 döndürür ve bunun olasılığı tam olarak $\varepsilon$'dur. Rastgele dünyada $Z = g^c$ olur; $c$ düzgün dağılır ve $a$'dan, $b$'den ve $\mathcal{A}$'nın rastgele seçimlerinden bağımsızdır. Bu yüzden $Z$ düzgün dağılır ve $Z'$'nden bağımsızdır, $\Pr[Z = Z']$ de tam olarak $1/q$'dur. Avantaj $\lvert \varepsilon - 1/q \rvert \ge \varepsilon - 1/q$'dur ve ek maliyet bir eşitlik testidir.
:::

::: solution exr:dlgc-randomize
$X = g^x$, $Y = g^y$, $Z = g^z$ ve $d = z - xy$ yazın. @eq:dlgc-defect eşitliğinden önceki hesap gereğince görüntülerin üsleri $x' = wx + u$, $y' = y + v$ ve $z' = x' y' + wd$'dir.

$d = 0$ olsun. O zaman her görüntü bir Diffie-Hellman üçlüsüdür. Bir $(x_0, y_0, x_0 y_0)$ hedefini sabit tutalım. $wx + u = x_0$ ve $y + v = y_0$ denklemlerinin her $w$ için tek bir çözümü vardır: $(u, v) = (x_0 - wx, y_0 - y)$. Bu yüzden $(u, v, w)$'nin $q^3$ seçiminden tam olarak $q$ tanesi hedefi verir ve $q^2$ Diffie-Hellman üçlüsünün her birinin olasılığı $q/q^3 = 1/q^2$'dir. Görüntü, düzgün dağılımlı bir Diffie-Hellman üçlüsüdür.

$d \ne 0$ olsun. $(x', y', z')$ verildiğinde denklemler $w = (z' - x'y') d^{-1}$, sonra $v = y' - y$ ve $u = x' - wx$ olmasını zorunlu kılar. Tersine, bu değerler $(x', y', z')$ verir. Demek ki $(u, v, w) \mapsto (x', y', z')$ dönüşümü $(\mathbb{Z}/q\mathbb{Z})^3$'ün birebir örten bir dönüşümüdür ve düzgün dağılımlı bir $(u, v, w)$, düzgün dağılımlı bir görüntü verir. $a \mapsto g^a$ birebir örten olduğundan $(X', Y', Z')$, $\mathbb{G}^3$ üzerinde düzgün dağılır.

İspat, $q$'nun asal olduğunu tek bir yerde kullanır: her $d \ne 0$ için $d^{-1}$ vardır. Dönüşüm, yedi $X^w$, $g^u$, $g^v$, $Z^w$, $Y^u$, $X^{wv}$, $g^{uv}$ kuvvetini ve birkaç çarpımı, yani $O(\log q)$ grup işlemini gerektirir.
:::

::: solution exr:dlgc-double
$2^{1019} \equiv 1 \pmod{2039}$ olduğundan $2$ elemanı örnek gruptadır. İkinci parçayı 2 ile çarpın: $(1777, 2 \cdot 930 \bmod 2039) = (1777, 1860)$. $(c_1, c_2) = (g^r, m h^r)$ ise $(c_1, 2 c_2) = (g^r, (2m) h^r)$, $2m$'yi şifreler. Alıcı $x = 123$ ile $1860 \cdot 1623 \bmod 2039 = 1060 = 2 \cdot 530$ elde eder.

İkinci kısım için yeni bir $s \leftarrow \mathbb{Z}/q\mathbb{Z}$ çekin ve $(c_1 g^s, c_2 h^s) = (g^{r+s}, m h^{r+s})$ döndürün. $s$ düzgün dağıldığından ve $r$'den bağımsız olduğundan $r + s$ üssü düzgün dağılır ve $r$'den bağımsızdır. Bu yüzden yeni ikilinin dağılımı tam olarak $\mathrm{Enc}(pk, m)$'nin dağılımıdır ve bunun için yalnızca $pk$ gerekir.
:::

::: solution exr:dlgc-elgamal-bit
$h = g^x$ ve $c_1 = g^r$ yazın. @eq:dlgc-legendre-parity gereğince $\bigl(\frac{h}{p}\bigr) = (-1)^x$, $\bigl(\frac{c_1}{p}\bigr) = (-1)^r$ ve $\bigl(\frac{h^r}{p}\bigr) = (-1)^{xr}$ olur. Demek ki $h^r$'nin sembolü, ancak ve ancak $h$ ve $c_1$'in sembollerinin ikisi de $-1$ ise $-1$'dir ve $pk$ ile $c_1$'den hesaplanabilir. Sembol çarpımsaldır, bu yüzden
$$ \Bigl( \frac{m}{p} \Bigr) = \Bigl( \frac{c_2}{p} \Bigr) \Bigl( \frac{h^r}{p} \Bigr) . $$
Euler ölçütü gereğince her sembol, üssü $(p-1)/2$ olan bir kuvvettir; bu yüzden üç kuvvet, yani $O(\log p)$ çarpma yeter.

Saldırgan, sembolü $+1$ olan $m_0 = 1$'i ve $g$ bir ilkel kök olduğu için sembolü $-1$ olan $m_1 = g$'yi gönderir. Meydan okumadaki mesajın sembolünü hesaplar ve $+1$ için $b' = 0$, $-1$ için $b' = 1$ döndürür. Her zaman haklıdır, bu yüzden avantajı $\lvert 1 - \frac12 \rvert = \frac12$'dir.
:::

::: solution exr:dlgc-pohlig-hellman
$h = 1000$ olsun. 32 modülündeki kısım için $x \equiv x_0 + 2 x_1 + 4 x_2 + 8 x_3 + 16 x_4$ yazın. $\gamma = 5^{1008} \bmod 2017 = 2016 = -1$ elemanının mertebesi 2'dir. $i$ adımında $h \cdot 5^{-(\text{bulunan basamaklar})}$'ın $2016/2^{i+1}$ kuvvetini alın. Sonuç, 0 basamağı için $1$, 1 basamağı için $-1$ olur:

- $1000^{1008} \equiv -1$, dolayısıyla $x_0 = 1$;
- $(1000 \cdot 5^{-1})^{504} \equiv 1$, dolayısıyla $x_1 = 0$;
- $(1000 \cdot 5^{-1})^{252} \equiv -1$, dolayısıyla $x_2 = 1$;
- $(1000 \cdot 5^{-5})^{126} \equiv -1$, dolayısıyla $x_3 = 1$;
- $(1000 \cdot 5^{-13})^{63} \equiv -1$, dolayısıyla $x_4 = 1$.

Demek ki $x \equiv 1 + 4 + 8 + 16 = 29 \pmod{32}$ olur.

9 modülündeki kısım için $\gamma = 5^{672} \bmod 2017 = 294$ elemanının mertebesi 3'tür. Önce $1000^{672} \equiv 1$ olduğundan birinci basamak 0'dır. Sonra $1000^{224} \equiv 294 = \gamma^1$ olduğundan ikinci basamak 1'dir ve $x \equiv 3 \pmod 9$ olur.

7 modülündeki kısım için $\gamma = 5^{288} \bmod 2017 = 1879$ elemanının mertebesi 7'dir ve $1000^{288} \equiv 891 = \gamma^2$ olur. Demek ki $x \equiv 2 \pmod 7$.

Bunları birleştirin. 32 modülünde $29$ olan $29, 61, 93, \ldots$ sayıları arasında 9 modülünde $3$ olan ilk sayı $93$'tür. Demek ki $x \equiv 93 \pmod{288}$ olur. $93 \equiv 2 \pmod 7$ olduğundan $x \equiv 93 \pmod{2016}$ elde ederiz ve gerçekten $5^{93} \equiv 1000 \pmod{2017}$ olur.

$2016$'nın en büyük asal çarpanı 7'dir, bu yüzden logaritmanın tamamı birkaç düzine işleme mal olur. Mertebenin bütün asal çarpanları küçükse, mertebe büyük olduğunda bile maliyet küçük kalır. @prop:eccr-pohlig-hellman gereğince herhangi bir devirli grupta logaritma, yalnızca en büyük asal mertebeli alt grubundaki kadar zordur. Değişim, mertebesinin büyük bir asal çarpanı olan bir grup gerektirir.
:::

::: solution exr:dlgc-index-target
Program $1777 \cdot 7^{36} \equiv 972 = 2^2 \cdot 3^5 \pmod{2039}$ verir. Demek ki
$$ \log 1777 \equiv 2 L_2 + 5 L_3 - 36 = 2688 + 6390 - 36 = 9042 \equiv 890 \pmod{2038} . $$
@ex:dlgc-index-calculus içindeki gibi $\log 4 = 650$'dir ve $4^y = 1777$, $650 y \equiv 890 \pmod{2038}$ verir. 2'ye bölün: $325 y \equiv 445 \pmod{1019}$. $325 \cdot 301 = 97\,825 = 96 \cdot 1019 + 1$ olduğundan $y \equiv 445 \cdot 301 \equiv 456 \pmod{1019}$ elde ederiz. Bu, @ex:dlgc-exchange içindeki gizli $b$ üssüdür.
:::

::: solution exr:dlgc-safe-prime
1. $(\mathbb{Z}/p\mathbb{Z})^\times$ grubu $2q$ mertebeli devirli bir gruptur. Devirli bir grubun, mertebesini bölen her mertebeden tek bir alt grubu vardır. $y \mapsto y^2$ dönüşümü, çekirdeği $\{1, -1\}$ olan bir homomorfizmadır, bu yüzden görüntüsü $\mathbb{G}$'nin $2q/2 = q$ elemanı vardır. Demek ki $\mathbb{G}$, $q$ mertebeli tek alt gruptur. $y = z^2$ ise Fermat teoremi gereğince $y^q = z^{p-1} = 1$ olur. $Y^q - 1$ polinomunun $p$ asalı modülünde en çok $q$ kökü vardır ve $q$ kare onun kökleridir. Demek ki kökleri tam olarak karelerdir.
2. $q$ tek sayı olduğundan $p > 2$ modülünde $(-1)^q = -1 \ne 1$ olur, bu yüzden madde 1 gereğince $-1 \notin \mathbb{G}$'dir. $m \in \{1, \ldots, q\}$ için $(m^q)^2 = m^{p-1} = 1$ olur; bu yüzden $m^q = \pm 1$ ve $(p - m)^q \equiv (-1)^q m^q = -m^q$ olur. Demek ki $m^q$ ve $(p - m)^q$'dan tam olarak biri 1'dir ve $m$ ile $p - m$'den tam olarak biri $\mathbb{G}$ içindedir. $m$'yi, $m^q \equiv 1$ ise $m$ olarak, değilse $p - m$ olarak kodlayın. $m \le q$ ve $p - m \ge q + 1$ olduğundan $y$'nin kodunu, $y \le q$ ise $y$ olarak, $y > q$ ise $p - y$ olarak çözün.
3. Burada $q = 1019$'dur. $3^{1019} \equiv 1 \pmod{2039}$ olduğundan 3 tam sayısı 3 olarak kodlanır. $7^{1019} \equiv -1$ olduğundan 7 tam sayısı $2039 - 7 = 2032$ olarak kodlanır ve $2032^{1019} \equiv 1$ olur.
:::

::: solution exr:dlgc-squares
$S$ kareler için algoritma olsun ve $X = g^a$ ile $Y = g^b$ yazın.

1. $(a + b)^2 - a^2 - b^2 = 2ab$ olduğundan üç çağrı $W = S(XY)\, S(X)^{-1} S(Y)^{-1} = g^{2ab}$ verir. $q$ tek sayı olduğundan $2$'nin $q$ modülünde tersi $(q + 1)/2$'dir ve $W^{(q+1)/2} = g^{ab}$ olur.
2. Bir $T = g^t$ elemanı için yeni, düzgün dağılımlı bir $u$ çekin ve $S'(T) = S(T g^u)\, T^{-2u}\, g^{-u^2}$ koyun. $T$ ne olursa olsun $T g^u$ girdisi düzgün dağılır, bu yüzden $S$ onun üzerinde $\varepsilon$ olasılıkla başarılı olur. O zaman $S(T g^u) = g^{(t + u)^2} = g^{t^2} T^{2u} g^{u^2}$ ve $S'(T) = g^{t^2}$ olur. Madde 1'de $S$ yerine $S'$ kullanın. Üç çağrının her biri $1 - \varepsilon$ olasılıkla başarısız olur; bu yüzden birleşim sınırı gereğince üçü de en az $1 - 3(1 - \varepsilon) = 3\varepsilon - 2$ olasılıkla başarılı olur. Bu, her $(X, Y)$ girdisi için geçerlidir.
3. $\mathcal{C}$, hesaplamalı problemi $\varepsilon$ avantajla çözsün. $X = g^a$ verildiğinde bağımsız ve düzgün dağılımlı $u$ ve $v$ çekin ve $\mathcal{C}$'yi $(X g^u, X g^v) = (g^{a+u}, g^{a+v})$ üzerinde çalıştırın. $a + u$ ve $a + v$ üsleri bağımsızdır ve düzgün dağılır, bu yüzden $\mathcal{C}$ kendi girdi dağılımını görür. $\varepsilon$ olasılıkla $V = g^{(a+u)(a+v)} = g^{a^2} X^{u+v} g^{uv}$ döndürür. $V X^{-(u+v)} g^{-uv} = g^{a^2}$ döndürün. Bu, her $X$ için $\varepsilon$ olasılıkla başarılı olur.
:::

::: solution exr:dlgc-hashed-elgamal
Meydan okumanın $r$ üssünü başta çekin; saldırgan meydan okumadan önce $r$ hakkında hiçbir şey görmez, bu yüzden oyun değişmez. $Z^* = g^{xr}$ olsun ve $H$'yi, yeni bir nokta sorulduğunda yeni ve düzgün dağılımlı dizgilerle doldurulan bir tablo olarak ele alın.

$G_0$ oyunu gerçek oyundur. Anahtar $pk = g^x$'tir. $m_0, m_1$ gelince meydan okuyan $b$ çeker ve $(g^r, H(Z^*) \oplus m_b)$ gönderir. $H$ kâhini, meydan okumadan önceki ve sonraki bütün sorguları tablosundan cevaplar.

$G_1$ oyunu aynıdır; yalnız meydan okuma, yeni ve düzgün dağılımlı bir $k \in \{0,1\}^\ell$ için $(g^r, k \oplus m_b)$'dir ve $Z^*$'daki bir sorgu, tablodan $k$'den bağımsız, kendine ait yeni bir değer alır.

$E$, $\mathcal{A}$'nın herhangi bir anda $H$'ye $Z^*$'ı sorması olayı olsun. İki oyunu aynı $x$, $r$, $b$, $\mathcal{A}$'nın aynı rastgele seçimleri ve aynı tablo değerleriyle çalıştırın ve $k$, $H(Z^*)$'ın $G_0$'daki değeri olsun. $E$ gerçekleşene kadar iki oyun $\mathcal{A}$'ya aynı dizgileri gösterir; bu yüzden $E$'ye kadar aynıdırlar ve $E$'nin olasılığı ikisinde de aynıdır. @lem:secd-difference gereğince şu geçerlidir:
$$ \Bigl\lvert \Pr[b' = b \text{, oyun: } G_0] - \Pr[b' = b \text{, oyun: } G_1] \Bigr\rvert \le \Pr[E \text{, oyun: } G_1] . $$
$G_1$'de $k \oplus m_b$ dizgisi düzgün dağılır ve $b$'den ve $\mathcal{A}$'nın gördüğü diğer her şeyden bağımsızdır. Bu yüzden $\Pr[b' = b \text{, oyun: } G_1] = \frac12$ ve $\mathrm{Adv}(\mathcal{A}) \le \Pr[E \text{, oyun: } G_1]$ olur.

$\mathcal{B}$ saldırganı, $x, r$ düzgün dağılımlı olmak üzere $(X, Y) = (g^x, g^r)$ alır. $\mathcal{A}$'ya $pk = X$ gönderir. $H$ için kendi tablosunu tutar ve meydan okumadan önceki ve sonraki her sorguyu, yeni noktalar için yeni ve düzgün dağılımlı dizgilerle, tablodan cevaplar. $m_0, m_1$ gelince $b$ ve düzgün dağılımlı bir $k$ çeker ve $(Y, k \oplus m_b)$ gönderir. Bunlar tam olarak $G_1$'in dağılımlarıdır: anahtar ve $c_1$ düzgün dağılır, tablo bağımsız bir rastgele fonksiyondur ve $k$ tablodan bağımsızdır. Sonunda $\mathcal{B}$, $\mathcal{A}$'nın sorduğu en çok $Q$ noktadan düzgün rastgele seçilen birini döndürür. $E$ gerçekleşirse $Z^* = g^{xr}$ bunların arasındadır ve $\mathcal{B}$ onu en az $1/Q$ olasılıkla seçer. Demek ki $\mathrm{Adv}_{\mathrm{CDH}}(\mathcal{B}) \ge \Pr[E \text{, oyun: } G_1]/Q$ ve $\mathrm{Adv}(\mathcal{A}) \le Q \cdot \mathrm{Adv}_{\mathrm{CDH}}(\mathcal{B})$ olur. $\mathcal{B}$'nin ek işi, tablo ve bir rastgele seçimdir.
:::

::: solution exr:dlgc-generic-cdh
@thm:dlgc-generic-bound teoreminin ispatını izleyin. $\mathsf{G}_0$ oyununda kâhin, $F_k = a_k + b_k X + c_k Y$ olmak üzere $(F_k, s_k)$ ikililerini tutar ve $1$, $X$ ve $Y$ için üç ikiliyle başlar. $F = F_i \pm F_j$ olan bir çağrıya, bir $k$ için $F(x, y) = F_k(x, y)$ ise eski $s_k$ dizgisiyle, değilse kullanılmamış yeni bir dizgiyle cevap verir. $\mathsf{G}_1$ oyununda test, polinomlar olarak $F = F_k$'dir ve $x$ ile $y$ sonda çekilir. $E$, $\mathsf{G}_1$'in son listesindeki iki farklı polinomun $(x, y)$'de aynı değeri alması olayı olsun. Oyunlar $E$'ye kadar aynıdır. Listede en çok $m + 3$ kayıt, dolayısıyla en çok $(m + 3)(m + 2)/2$ ikili vardır. İki farklı kaydın farkı, toplam derecesi en çok 1 olan sıfırdan farklı bir polinomdur ve düzgün dağılımlı $(x, y)$ noktasında en çok $1/q$ olasılıkla sıfır olur. Bu yüzden $\Pr[E] \le (m + 3)(m + 2)/(2q)$ olur.

Şimdi $s$, algoritmanın döndürdüğü dizgi olsun ve $E$'nin gerçekleşmediğini varsayalım; o zaman iki oyunun listesi ve $s$'si aynıdır. İki durum vardır.

- $s$ dizgisi listedeki bir $s_k$'dir. $\mathsf{G}_0$'da $F_k(x, y)$'nin yerini tutar ve $\sigma$ birebir olduğundan $s = \sigma(xy)$ ancak ve ancak $F_k(x, y) = xy$ ise geçerlidir. $F_k - XY$ polinomu sıfırdan farklıdır ve toplam derecesi 2'dir. $\mathsf{G}_1$'de liste ve $s$, $(x, y)$'ye bağlı değildir, bu yüzden bu en çok $2/q$ olasılıkla olur.
- $s$ dizgisi listede değildir. Bir $k$ için $xy = F_k(x, y)$ ise $\sigma(xy) = s_k \ne s$ olur. Değilse $\sigma(xy)$ henüz kullanılmamış bir dizgidir ve en az $q - (m + 3)$ tane olan böyle dizgiler arasında düzgün dağılır. Bu yüzden $s = \sigma(xy)$ en çok $1/(q - m - 3)$ olasılıkla olur.

Birlikte, kazanma olasılığı en çok şudur:
$$ \frac{(m + 3)(m + 2)}{2q} + \frac{2}{q} + \frac{1}{q - m - 3} . $$
Demek ki logaritmada olduğu gibi, makul bir şans için yaklaşık $\sqrt{q}$ işlem gerekir.
:::

::: solution exr:dlgc-light-fails
Saldırgan iki farklı $m_0, m_1$ mesajını gönderir ve $(u_1, u_2, e, v)$ meydan okumasını alır. $(u_1, u_2, e g_1, v)$'nin şifresinin çözülmesini ister. $g_1 \ne 1$ olduğundan bu, meydan okumadan farklıdır; dolayısıyla sorguya izin vardır. Dört parçanın hepsi $\mathbb{G}$ içindedir ve $v = u_1^{x_1} u_2^{x_2}$ testi $e$'ye bakmaz, bu yüzden meydan okumadaki gibi geçer. Cevap $e g_1 (u_1^{z_1} u_2^{z_2})^{-1} = g_1 m_b$'dir. Saldırgan $g_1$'e böler, $m_0$ ve $m_1$ ile karşılaştırır ve her zaman haklı çıkar. Avantajı $\frac12$'dir.

Tam şemada aynı sorgu için $\alpha' = H^s(u_1, u_2, e g_1)$ olur. $\alpha' \ne \alpha = H^s(u_1, u_2, e)$ ise meydan okumanın dürüst ikilisi şu test değerini verir:
$$ u_1^{x_1 + y_1 \alpha'} u_2^{x_2 + y_2 \alpha'} = c^r d^{r \alpha'} = v \, d^{r(\alpha' - \alpha)} , $$
bu değer, $d^r = 1$ olmadıkça, yani $r = 0$ ya da $d = 1$ olmadıkça $v$'den farklıdır. Bu yüzden alıcı, en çok $2/q$ olasılıklı bir durum dışında sorguyu reddeder. $\alpha' = \alpha$ ise iki üçlü, özeti aynı olan farklı girdilerdir; yani saldırgan $H^s$'nin bir çakışmasını bulmuştur.
:::

::: solution exr:dlgc-cramer-shoup-full
Adım 1. $\mathcal{B}_1$ ayırt edicisi $(X, Y, Z) = (g^w, g^r, Z)$ alır. $g_1 = g$ ve $g_2 = X$ koyar, $x_1, x_2, y_1, y_2, z_1, z_2$ ile bir $s$ özet anahtarı çeker ve $c$, $d$, $h$ ile $s$'yi yayımlar. Gizli anahtarın tamamını bilir, bu yüzden meydan okumadan önceki ve sonraki her sorguyu şifre çözme kuralıyla cevaplar. $m_0, m_1$ gelince $b$ çeker ve şunu gönderir:
$$ (u_1^*, u_2^*, e^*, v^*) = \bigl( Y, \; Z, \; Y^{z_1} Z^{z_2} m_b, \; Y^{x_1 + y_1 \alpha^*} Z^{x_2 + y_2 \alpha^*} \bigr), \qquad \alpha^* = H^s(Y, Z, e^*) . $$
$b' = b$ ise 1 döndürür. Birinci dünyada meydan okuma, $m_b$'nin dürüst bir şifrelemesidir; bu yüzden @thm:dlgc-cramer-shoup teoreminin ispatındaki gibi $\mathrm{Adv}(\mathcal{A}) \le \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{B}_1) + \lvert P_1 - \frac12 \rvert$ olur; burada $P_1$, ikinci dünyada $b' = b$ olması olasılığıdır.

Adım 2. İkinci dünyada $c'$ düzgün dağılımlı olmak üzere $Z = g_1^{c'}$ olur. $E$, $c' = wr$ olayı olsun; $\Pr[E] = 1/q$'dur. $\log u_2 = w \log u_1$ olan bir sorguya dürüst deyin. Oyun 1 ikinci dünyadır. Oyun 2 aynıdır, yalnız dürüst olmayan her sorgu $\bot$ alır. $F$, dürüst olmayan bir sorgunun testten geçmesi olayı olsun. Oyunlar $F$'ye kadar aynıdır.

$c' \ne wr$ olan $w$, $r$ ve $c'$'yü sabit tutalım; bunlar altı anahtar üssünden, $s$'den ve $\mathcal{A}$'nın rastgele seçimlerinden bağımsızdır. Oyun 2'de dürüst cevaplar anahtara yalnızca $c$, $d$ ve $h$ üzerinden bağlıdır; meydan okuma da $e^*$ ve $v^*$'ı ekler. Bu yüzden $\mathcal{A}$'nın görünümü $(x_1, x_2, y_1, y_2)$'ye yalnızca şu doğrusal formlar üzerinden bağlıdır:
$$ f_1 = x_1 + w x_2, \quad f_2 = y_1 + w y_2, \quad f_3 = r x_1 + c' x_2 + \alpha^* (r y_1 + c' y_2) , $$
burada $f_3 = \log v^*$ ancak meydan okumadan sonra devreye girer. Görünüm verildiğinde dört üs, bu denklemlerin çözümleri üzerinde düzgün dağılır. $\log u_1 = t$, $\log u_2 = t_2 \ne wt$ ve özeti $\alpha$ olan, dürüst olmayan bir sorgu, ancak ve ancak $f_4 = t x_1 + t_2 x_2 + \alpha (t y_1 + t_2 y_2)$ değeri $\log v$'ye eşitse geçer. Dört durum vardır.

- Meydan okumadan önceki bir sorgu. $f_1, f_2, f_4$ formları bağımsızdır, çünkü $x_1, x_2, y_1$'e karşılık gelen minör $w t - t_2 \ne 0$'dır. Bu yüzden sorgu $1/q$ olasılıkla geçer.
- Meydan okumadan sonra, $(u_1, u_2, e) = (u_1^*, u_2^*, e^*)$ olan bir sorgu. O zaman $v \ne v^*$ olur, oysa test değeri $v^*$'dır; bu yüzden hiçbir zaman geçmez.
- Meydan okumadan sonra, başka bir üçlü ve $\alpha = \alpha^*$ olan bir sorgu. Bu olaya $C$ deyin.
- Meydan okumadan sonra, $\alpha \ne \alpha^*$ olan bir sorgu. $f_1, f_2, f_3, f_4$'ün matrisinin determinantı $-(c' - wr)(t_2 - wt)(\alpha - \alpha^*) \ne 0$'dır, bu yüzden sorgu $1/q$ olasılıkla geçer.

Birleşim sınırı $\Pr[F \wedge E \text{ değil}] \le \Pr[C \text{, Oyun 2'de}] + Q/q$ verir. Çakışma bulucu $\mathcal{B}_2$, $s$'yi alır, $w$ dâhil diğer her şeyi kendisi çeker ve Oyun 2'yi çalıştırır; dürüst sorguları $u_2 = u_1^w$ testiyle ayırt edebilir. $C$ gerçekleştiğinde özeti aynı olan iki üçlüyü döndürür. Demek ki $\Pr[C \text{, Oyun 2'de}] \le \mathrm{Adv}_{\mathrm{CR}}(\mathcal{B}_2)$ olur.

Adım 3. Oyun 2'de, $c' \ne wr$ verildiğinde, görünüm $(z_1, z_2)$'ye yalnızca $\eta = z_1 + w z_2$ ve $k = r z_1 + c' z_2$ üzerinden bağlıdır ve $e^* = g_1^k m_b$ olur. Hafif şemanın ispatındaki gibi $k$ düzgün dağılır ve $\eta$'dan, diğer üslerden ve $b$'den bağımsızdır. Bu yüzden $e^*$ düzgün dağılır ve $b$'den bağımsızdır. $v^*$ değeri; $e^*$, $s$, $w$, $r$, $c'$ ve $x_1, x_2, y_1, y_2$'nin bir fonksiyonudur. Demek ki görünümün tamamının dağılımı $b$'ye bağlı değildir ve $\Pr[b' = b \wedge E \text{ değil, Oyun 2'de}] = \frac12 \Pr[E \text{ değil}]$ olur.

Adımları birleştirin. $\Pr[b' = b \text{, Oyun 1'de}]$'i $E$'ye göre ayırın. $E$'li parça, $\frac12 \Pr[E]$'den en çok $\frac12 \Pr[E] = 1/(2q)$ kadar farklıdır. $E$'siz parça, Oyun 2'deki aynı parçadan en çok $\Pr[F \wedge E \text{ değil}]$ kadar farklıdır. Demek ki
$$ \Bigl\lvert P_1 - \tfrac12 \Bigr\rvert \le \frac{1}{2q} + \mathrm{Adv}_{\mathrm{CR}}(\mathcal{B}_2) + \frac{Q}{q} \le \mathrm{Adv}_{\mathrm{CR}}(\mathcal{B}_2) + \frac{Q + 1}{q} , $$
olur ve Adım 1 sınırı verir. $\mathcal{B}_1$ de $\mathcal{B}_2$ de $\mathcal{A}$'nın süresi artı $O(Q)$ kuvvet sürede çalışır.
:::

::: solution exr:dlgc-relations
$\ell = \ln p$ ve $\ell_2 = \ln \ln p$ yazın; o zaman $B = e^{(c + o(1)) \sqrt{\ell \ell_2}}$ olur. Buradan
$$ u = \frac{\ln p}{\ln B} = \frac{1 + o(1)}{c} \sqrt{\ell / \ell_2} , $$
elde edilir; bu sonsuza gider ve büyük $p$ için $\ell^{1/2}$'den küçüktür. $\ln u = \frac12 \ell_2 (1 + o(1))$ olduğundan $u \ln u = \frac{1 + o(1)}{2c} \sqrt{\ell \ell_2}$ elde ederiz. Demek ki bir $r^k \bmod p$ kuvveti $u^{-u(1 + o(1))} = L_p[1/2, 1/(2c)]^{-1}$ olasılıkla pürüzsüzdür.

Bağıntılar. Yaklaşık $\pi(B) \le B = L_p[1/2, c]$ bağıntı gerekir ve her biri ortalama olarak $L_p[1/2, 1/(2c)]$ deneme gerektirir. Bir deneme, $p$ modülünde bir çarpma ve bir pürüzsüzlük testidir, bu yüzden $L_p[1/2, o(1)]$'e mal olur. Çarpım $L_p[1/2, c + 1/(2c)]$'dir.

Doğrusal cebir. Sistemin $n \approx \pi(B) \le L_p[1/2, c]$ bilinmeyeni vardır. Her bağıntının sıfırdan farklı en çok $\log_2 p$ elemanı vardır, bu yüzden sistem seyrektir ve $p - 1$ modülünde $n^{2 + o(1)} = L_p[1/2, 2c]$ işleme mal olur.

Toplam. Maliyet $L_p[1/2, \max(c + 1/(2c), 2c)]$'dir. $c + 1/(2c)$ fonksiyonu en küçük değeri olan $\sqrt{2}$'yi $c = 1/\sqrt{2}$'de alır ve orada $2c = \sqrt{2}$ de olur. $c < 1/\sqrt{2}$ için birinci terim, $c > 1/\sqrt{2}$ için ikinci terim $\sqrt{2}$'den büyüktür. Demek ki $c = 1/\sqrt{2}$, toplamı $L_p[1/2, \sqrt{2}]$ yapan en iyi seçimdir. Bir pürüzsüz $t r^s$ değeri bulan son adım $L_p[1/2, 1/(2c)]$ deneme gerektirir ve daha az maliyetlidir.

Deneme bölmesi. $B$'ye kadar olan $\pi(B)$ asalla bölerek yapılan bir test $L_p[1/2, c]$ işleme mal olur. O zaman bağıntılar $L_p[1/2, 2c + 1/(2c)]$'ye mal olur ve bu her zaman doğrusal cebirden fazladır. En küçük değeri $c = 1/2$'dedir ve toplam $L_p[1/2, 2]$ olur. Demek ki hızlı bir pürüzsüzlük testi sabit için önemlidir. T4'ün eliptik eğri yöntemi, sezgisel bir sayımla, böyle bir test verir.
:::

::: solution exr:dlgc-compute
Program aşağıdaki sayıları verir. 572 için sıçramalar, iki kangurunun sıçramalarının toplamıdır. Ortalama ve en büyük sayı, ayarın başarılı olduğu hedefler üzerindendir.

| $(k, N)$ | 572 için sıçrama | 123'ü buldu | 1019 hedefte başarısızlık | Ortalama sıçrama | En çok sıçrama |
| --- | --- | --- | --- | --- | --- |
| $(5, 20)$ | 215 | evet | 0 | 122.7 | 221 |
| $(6, 32)$ | 166 | hayır | 802 | 56.5 | 80 |
| $(7, 48)$ | 102 | evet | 0 | 89.3 | 123 |
| $(8, 64)$ | 77 | evet | 2 | 113.8 | 164 |

Üç iyi ayarın ortalamaları $3.84\sqrt{q}$, $2.80\sqrt{q}$ ve $3.57\sqrt{q}$'dur. $(6, 32)$ ayarı 1019 hedefin 802'sinde başarısız olur.

Bir yerden yapılan sıçrama yalnızca o yere bağlıdır. Bu yüzden bir hedeften başlayan yabani yol sabit bir dizidir ve bir kez karşılaşan iki yabani yol birlikte devam eder. Dolayısıyla 1019 hedefin yolları, sokakların bir otoyolda birleşmesi gibi, birkaç uzun yolda birleşir. Bir hedef, yolu evcil kangurunun indiği hiçbir yere inmeden tuzağı geçtiğinde başarısız olur ve yolu kötü bir otoyola katılan her hedef onunla birlikte başarısız olur. $(6, 32)$ için evcil kanguru, ortalama $8.3$'lük sıçramalarla yalnızca 266 uzaklık gider. Program, başarısız olan 802 yolun hepsinin 1034 elemanından, sonra 1550 ve 1556'dan geçtiğini gösterir. Oradan itibaren ortak yol, evcil yolun bütün yerlerinin üzerinden atlar. Demek ki tek bir şanssız yol, 802 hedefin sonucunu bir defada belirler ve başarısızlıklar bağımsız denemeler değildir. Hedefler üzerinden bir başarısızlık sayımı, tek bir hedef için başarı şansını ölçmez. @alg:dlgc-kangaroo algoritmasının 9. adımındaki gibi yeni bir sıçrama boyları seçimi, yeni bir yollar kümesi verir.
:::

::: solution exr:dlgc-lean
```lean
example {G : Type*} [Group G] (g : G) (a b : ℕ) (h : orderOf g = 1019) :
    g ^ a = g ^ b ↔ a % 1019 = b % 1019 := by
  rw [pow_eq_pow_iff_modEq, h]
  exact Iff.rfl
```
İlk yeniden yazma, kuvvetlerin eşitliğini `a ≡ b [MOD orderOf g]` ifadesine dönüştürür, ikincisi 1019 mertebesini yerine koyar. `Nat.ModEq n a b` bağıntısı `a % n = b % n` olarak tanımlıdır; bu yüzden iki taraf aynı önermedir ve `Iff.rfl` hedefi kapatır.
:::
