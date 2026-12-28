---
title: "Yanlış ton"
source: content/C6-signal-processing/02-sampling/01-smpl-opening.md
source_hash: "cf895033"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program 7000 Hz'lik bir ton çalar ve ucuz bir kayıt cihazı saniyede 8000 sayı yazar. Sayıları geri çaldığınızda 1000 Hz duyarsınız. Kayıt cihazının bir kusuru yoktur. Sayıları 1000 Hz için de doğrudur.

Bunu elle kontrol edebilirsiniz. Tonun bir örneği, bir $n$ tam sayısı için $\cos(2\pi \cdot 7000 \cdot \frac{n}{8000})$'dir. $7000 = 8000 - 1000$ olduğundan açı $2\pi n - 2\pi \cdot 1000 \cdot \frac{n}{8000}$'dir. Kosinüs $2\pi n$'yi görmez, işareti de görmez. Demek ki örnek, her $n$ için $\cos(2\pi \cdot 1000 \cdot \frac{n}{8000})$'e eşittir.

## Katlanma

Bu bölümde $F > 0$ örnekleme hızı, yani saniyede kaç örnek aldığımızdır. $t$ zamanının bir $f$ fonksiyonunun örnekleri, $n \in \mathbb{Z}$ için $x[n] = f(\frac nF)$ sayılarıdır.

::: proposition prop:smpl-folding (Bir tonun katlanması) {lean="none: this library has only part 1 of four, not the frequency to which a tone folds"}
$F > 0$ ve $\nu$ bir gerçek sayı olsun. $r = \nu - F \lfloor \nu/F \rfloor$ koyun; o zaman $0 \le r < F$ olur. $r \le \frac F2$ ise $\nu_0 = r$ ve $s = 1$, $r > \frac F2$ ise $\nu_0 = F - r$ ve $s = -1$ olsun.

1. Bütün $j$ ve $n$ tam sayıları için $\cos(2\pi \nu \frac nF) = \cos(2\pi |\nu - jF| \frac nF)$.
2. $[0, \frac F2]$ içinde, $j$ tam sayı olmak üzere $|\nu - jF|$ biçiminde yalnız bir sayı vardır. Bu sayı $\nu_0$'dır.
3. Her $n$ tam sayısı için $\sin(2\pi \nu \frac nF) = s \sin(2\pi \nu_0 \frac nF)$. $\nu_0$, $0$ ya da $\frac F2$ ise bu sayıların hepsi $0$'dır.
4. $[0, \frac F2]$ içindeki iki farklı frekansın kosinüslerinin örnekleri farklıdır.
:::

Madde 1, yukarıdaki hesaptır. Madde 2 için, $jF$ noktaları doğruyu böler ve her sayının bunların en yakınına uzaklığı en çok $\frac F2$'dir. @exr:smpl-folding ayrıntıları ister. $\nu = \frac F2$ için hem $j = 0$ hem de $j = 1$, $\frac F2$ değerini verir, ama değer yine de biriciktir.

$\frac F2$ frekansına $F$ hızının **katlanma frekansı** (folding frequency) denir. Ad, @fig:smpl-folding içindeki grafikten gelir. Frekansları bir kâğıt şeridin üzerine işaretleyin ve şeridi $\frac F2$'nin her katında katlayın. O zaman örnekleri aynı olan bütün frekanslar üst üste gelir.

::: algorithm alg:smpl-fold (Katlanmış frekans)
1. girdi: bir $\nu$ frekansı ve bir $F > 0$ hızı.
2. $r = \nu - F\lfloor \nu/F \rfloor$ kalanını hesaplayın.
3. $r > \frac F2$ ise $F - r$ frekansını ve $-1$ işaretini döndürün.
4. çıktı: öteki durumda $r$ frekansı ve $1$ işareti.
:::

```go file=examples/C6/sampling/fold.go region=fold
r := nu - F*math.Floor(nu/F) // 0 <= r < F
if r > F/2 {
    return F - r, -1
}
return r, 1
```

::: example ex:smpl-chord (Bir tonu fazla yüksek olan bir akor)
Bir akorun frekansları, $4 : 6 : 9$ oranında, $2000$, $3000$ ve $4500$ Hz'dir. Onu $F = 8000$'de örnekliyoruz. İlk iki ton $4000$ Hz'in altındadır ve olduğu gibi kalır. Üçüncüsü için $r = 4500 > 4000$'dir, dolayısıyla $\nu_0 = 8000 - 4500 = 3500$ olur. $4 : 6 : 7$ oranında $2000$, $3000$ ve $3500$ Hz duyarsınız. Üçüncü ton bir sinüsse işaretini de değiştirir.
:::

Bu etkinin adı [[aliasing|örtüşmedir]]: tek bir örnek listesinin arkasında birkaç frekans vardır ve bunların her biri ötekilerin bir örtüşme frekansıdır.

::: pitfall pit:smpl-too-late
Örnekler üzerindeki hiçbir hesap katlanmayı geri alamaz, çünkü $7000$ Hz ve $1000$ Hz için listeler eşittir. Örtüşmeye karşı ne yapılacaksa örneklemeden önce yapılmalıdır (@sec:smpl-space).
:::

## Bir filmdeki tekerlek

Bir film saniyede $24$ resim çeker. Tek bir beyaz işareti olan bir tekerlek saniyede $23$ tur atar. İki resim arasında işaret, bir turun $\frac{23}{24}$'ü kadar ileri gider. Ekranda bu, bir turun $\frac{1}{24}$'ü kadar geri gitmekle aynı görünür. Demek ki tekerlek saniyede bir kez geriye dönüyor gibi görünür.

Dönen bir işaretin bir yönü vardır, bir kosinüsün ise yoktur. İşareti $e^{2\pi i \nu t}$ ile betimliyoruz; burada pozitif bir $\nu$ bir yönü, negatif bir $\nu$ öteki yönü gösterir. $e^{2\pi i \nu t}$'nin $F$ hızındaki örnekleri, her $j$ tam sayısı için $e^{2\pi i (\nu - jF)t}$'nin örnekleridir. Şimdi $(-\frac F2, \frac F2]$ içinde yalnız bir $\nu - jF$ değeri vardır ve onun işareti gördüğünüz yöndür. @prop:smpl-folding önermesindeki $s$ işareti, bu yönün bir sinüsteki izidir.

::: check chk:smpl-opening
1. Hız $8$ kHz olduğunda $0$ ile $30$ kHz arasındaki hangi frekanslar $1$ kHz gibi duyulur?
2. Saniyede $24$ resimli bir film, saniyede $49$ tur atan tek işaretli bir tekerleği gösteriyor. Ne görürsünüz?
:::
