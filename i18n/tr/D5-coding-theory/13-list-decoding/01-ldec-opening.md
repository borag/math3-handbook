---
title: "Uzaklığın yarısından çok hata"
source: content/D5-coding-theory/13-list-decoding/01-ldec-opening.md
source_hash: "3b820a9d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{RS}_{32}[32, 4]$ kodunun en küçük uzaklığı 29'dur, dolayısıyla tek türlü çözme yarıçapı 14'tür. 15 hatayla bir kelime, yanlış bir kod kelimesine, gönderilen kod kelimesine olduğundan daha yakın olabilir. Ama yanlış bir kod kelimesi ne sıklıkta bu kadar yakına gelir? $\mathbb{F}_{32}$ üzerinde uzunluğu 32 olan bir $y$ kelimesini rastgele seçin. $y$'ye uzaklığı en çok 20 olan kod kelimelerinin ortalama sayısı şudur:
$$ \frac{32^4}{32^{32}} \sum_{j=12}^{32} \binom{32}{j} 31^{32-j} \approx 1.1 \cdot 10^{-4} , $$
burada $j$, uyuşan harfleri sayar. Demek ki uzaklığı en çok 20 olan bütün kod kelimelerinin listesinin genellikle bir elemanı vardır. Daha çok elemanı varsa alıcının başka bilgiye, örneğin iletideki bir sağlama toplamına ihtiyacı vardır.

::: definition def:ldec-radius (Çözme yarıçapı)
$C \subseteq A^n$ bir kod olsun. Bir çözücü her $y \in A^n$ kelimesini kod kelimelerinin sonlu bir kümesine göndersin; burada boş küme bir başarısızlıktır. Çözücünün **çözme yarıçapı** (decoding radius), şu özelliği taşıyan en büyük $e \le n$'dir: $d(y, c) \le e$ olan bütün $c \in C$ ve bütün $y$ için, $y$'nin yanıtı $c$'yi içerir.
:::

::: lean def:ldec-radius
:::

Yarıçapı $t < n$ olan sınırlı uzaklıkla çözmenin çözme yarıçapı $t$'dir. Yanıtlarının en çok bir elemanı olan bir çözücü, tek türlü çözme yarıçapını aşamaz.

::: definition def:ldec-list-decodable (Listeyle çözme)
Bir $C$ kodunun $e$ yarıçapıyla **listeyle çözme**si (list decoding), bir $y$ kelimesini, $B(y, e)$ yuvarındaki bütün kod kelimelerinin listesine gönderir. $0 \le \rho \le 1$ olsun ve $L \ge 1$ bir tam sayı olsun. Bir $C \subseteq A^n$ koduna, şu koşul sağlanıyorsa $(\rho, L)$-**listeyle çözülebilir kod** (list decodable code) denir:
$$ |C \cap B(y, \lfloor \rho n \rfloor)| \le L \qquad \text{şu değerlerin her biri için: } y \in A^n . $$ {#eq:ldec-list-decodable}
:::

::: lean def:ldec-list-decodable
:::

$L = 1$ için bu, $\lfloor \rho n \rfloor$ hatanın tek türlü çözülmesidir. Her kod $(1, |C|)$-listeyle çözülebilirdir, dolayısıyla tanım yalnızca $L$ küçük olduğunda yararlıdır.

$L$ küçükken $\rho$ ne kadar büyük olabilir? Kısım 13.2 ve 13.3 bunu yanıtlar. Listeyi nasıl hesaplarız? Kısım 13.4-13.7 bunu Reed-Solomon kodları için, katlılık denen bir $r \ge 1$ parametresiyle yanıtlar. Tablo, @alg:ldec-parameters ile hesaplanan, $\operatorname{RS}_{32}[32, 4]$ için sayıları verir.

| $r$ katlılığı | Uyuşması gereken harfler | Yarıçap | Denklemler |
| --- | --- | --- | --- |
| 1 | 13 | 19 | 32 |
| 2 | 12 | 20 | 96 |
| 3 | 11 | 21 | 192 |
| 4-16 | 11 | 21 | 320-4352 |
| 17 | 10 | 22 | 4896 |

$n - \sqrt{n(k - 1)} = 32 - \sqrt{96} \approx 22.2$ sayısı yöntemin sınırıdır (@fig:ldec-opening).

::: check chk:ldec-opening
1. Her zaman boş kümeyi döndüren çözücünün çözme yarıçapı nedir? @def:ldec-radius ona uygulanabilir mi?
2. $C$'nin en küçük uzaklığı $d \ge 2$ olsun. $e$ yarıçapıyla listeyle çözme, hangi $e$'ler için her zaman en çok bir kod kelimesi döndürür?
3. Alıcı üç kod kelimelik bir liste alıyor. Bunlardan birini seçmenin iki yolunu söyleyin.
:::
