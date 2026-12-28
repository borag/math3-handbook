---
title: Schnorr'un kimlik doğrulaması
source: content/C9-cryptography/08-digital-signatures/04-dsig-schnorr.md
source_hash: "33fafc7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İmzalamadan önce daha basit bir işe bakıyoruz. Bir ispatlayıcının gizli bir $x$'i, bir doğrulayıcının da açık $y = g^x$ değeri vardır. İspatlayıcı, doğrulayıcıyı $x$'i bildiğine ikna etmelidir. Bir parola bunu kötü yapar: onu bir kez gören bir dinleyici yeniden kullanabilir. Schnorr'un protokolü [@schnorr1991] her seferinde yeni bir konuşma kullanır ve bir dinleyici ondan, sonradan işe yarayacak hiçbir şey öğrenmez. Kısım 8.5 protokolü bir imzaya dönüştürür.

## Taahhüt, meydan okuma ve cevap

::: definition def:dsig-identification (Kimlik doğrulama şeması)
Bir **kimlik doğrulama şeması** (identification scheme), bir $\mathrm{Gen}$ algoritmasından, bir $\mathsf{P}$ ispatlayıcısından ve bir $\mathsf{V}$ doğrulayıcısından oluşur. $\mathrm{Gen}(1^\lambda)$ bir $(pk, sk)$ ikilisi döndürür; ispatlayıcı $sk$'yi, doğrulayıcı $pk$'yi alır. Bir çalıştırma üç hamleden oluşur.

1. İspatlayıcı rastgele seçimler yapar, bir $R$ taahhüdü hesaplar ve onu gönderir. Bir durum saklar.
2. Doğrulayıcı, $h$ elemanlı bir $\mathcal{C}$ kümesinden düzgün dağılımla bir $e$ meydan okuması çeker ve onu gönderir.
3. İspatlayıcı $sk$'den, durumundan ve $e$'den bir $s$ cevabı hesaplar ve onu gönderir.

Ardından doğrulayıcı $\mathsf{V}(pk, R, e, s) \in \{0, 1\}$ döndürür; burada $\mathsf{V}$ deterministik bir algoritmadır. $(R, e, s)$ üçlüsü bir konuşma kaydıdır. Doğrulayıcı her dürüst çalıştırmayı kabul ederse şema doğrudur.
:::

Durdurmak istediğimiz saldırı bir dinleyicinin saldırısıdır. Oyunda saldırgan $pk$'yi ve dürüst çalıştırmaların istediği kadar konuşma kaydını alır. Ardından dürüst bir doğrulayıcıya karşı ispatlayıcıyı oynar: bir $R$ gönderir, düzgün dağılımlı bir $e \in \mathcal{C}$ alır ve bir $s$ gönderir. Doğrulayıcı kabul ederse kazanır. Her verimli saldırgan ihmal edilebilir olasılıkla kazanıyorsa şema bir dinleyiciye karşı güvenlidir (@def:secd-negligible).

$R$'yi göndermeden önce meydan okumayı tahmin eden bir saldırgan, aşağıda Schnorr'un protokolü için gösterdiğimiz gibi, $1/h$ olasılıkla kazanır. Bu yüzden meydan okumaların kümesi büyük olmalıdır. Daha güçlü bir saldırı, saldırganın geçmeyi denemeden önce bazı çalıştırmalarda doğrulayıcıyı oynamasına izin verir. Burada o kavrama ihtiyacımız yok.

## Schnorr'un protokolü

$g$, Bölüm 6'daki gibi, mertebesi bir $q$ asalı olan bir grubu üretsin. Bu cildin örnek grubunda $g = 4$ elemanının mertebesi, $2039$ modülündeki tersinir elemanlar içinde $q = 1019$'dur. Gizli anahtar düzgün dağılımlı bir $x \in \mathbb{Z}/q\mathbb{Z}$, açık anahtar $y = g^x$'tir. Meydan okumalar, bir $h \le q$ için $\mathbb{Z}/q\mathbb{Z}$ içinde okunan $0, 1, \dots, h - 1$ sayılarıdır.

1. İspatlayıcı düzgün dağılımlı bir $k \in \mathbb{Z}/q\mathbb{Z}$ nonce'u çeker ve $R = g^k$ gönderir.
2. Doğrulayıcı düzgün dağılımlı bir $e$ meydan okuması gönderir.
3. İspatlayıcı $s = k + e x \bmod q$ gönderir.

Doğrulayıcı, şu sağlanıyorsa kabul eder:
$$ g^s = R \, y^e . $$ {#eq:dsig-schnorr-check}
Şema doğrudur: $g^q = 1$ olduğundan $g^s = g^{k + e x} = g^k (g^x)^e = R \, y^e$ olur. @fig:dsig-schnorr, sonraki örneğin sayılarıyla bir çalıştırma gösterir.

::: figure fig:dsig-schnorr {fig=c9-dsig-schnorr width=0.86}
Örnek grupta, $x = 123$ ve $k = 77$ nonce'uyla Schnorr'un protokolünün bir çalıştırması. İspatlayıcı $R = 4^{77} \bmod 2039 = 360$ taahhüdünde bulunur, doğrulayıcı $5$ meydan okumasını gönderir ve ispatlayıcı $s = 77 + 5 \cdot 123 = 692$ cevabını verir. Doğrulayıcı 2039 modülünde $4^{692} = 360 \cdot 572^5$ eşitliğini test eder; iki taraf da $272$'dir.
:::

::: example ex:dsig-two-runs (Aynı taahhütle iki çalıştırma)
$x = 123$ alın. O zaman $y = 4^{123} \bmod 2039 = 572$ olur. $k = 77$ nonce'uyla taahhüt $R = 4^{77} \bmod 2039 = 360$'tır.

$e = 5$ meydan okumasının cevabı $s = 77 + 5 \cdot 123 = 692$'dir. Doğrulayıcı $4^{692} \bmod 2039 = 272$ ve $572^5 \bmod 2039 = 182$ hesaplar ve $360 \cdot 182 = 65\,520 = 32 \cdot 2039 + 272$ olur. Kabul eder.

$e' = 9$ meydan okumasının cevabı $s' = 77 + 9 \cdot 123 = 1184 \equiv 165 \pmod{1019}$'dur. Doğrulayıcı $4^{165} \bmod 2039 = 828$ ve $572^9 \bmod 2039 = 614$ hesaplar ve $360 \cdot 614 = 221\,040 = 108 \cdot 2039 + 828$ olur. Kabul eder.

Şimdi birinin iki çalıştırmayı da gördüğünü varsayalım. Taahhüt aynıdır, bu yüzden şu elde edilir:
$$ x \equiv \frac{s - s'}{e - e'} = \frac{692 - 165}{5 - 9} \equiv 527 \cdot (-4)^{-1} \equiv 527 \cdot 764 \equiv 123 \pmod{1019} , $$
çünkü $-4 \equiv 1015$ ve $1015 \cdot 764 = 775\,460 = 761 \cdot 1019 + 1$ olur. İki çalıştırma anahtarı verir.
:::

Örnek genel bir olgudur. $(R, e, s)$ ve $(R, e', s')$'nün, aynı taahhütlü ve $e \ne e'$ olan, kabul edilmiş iki konuşma kaydı olduğunu varsayalım. İki doğrulamayı birbirine bölün: $g^{s - s'} = y^{e - e'} = g^{x (e - e')}$. $g$'nin mertebesi $q$ asalı ve $e - e' \not\equiv 0 \pmod q$ olduğundan şu elde edilir:
$$ x = (s - s') (e - e')^{-1} \bmod q . $$ {#eq:dsig-extract}
Bu, kabul edilen herhangi iki cevap için geçerlidir; yalnızca dürüst bir ispatlayıcının değil, hile yapan birinin cevapları için de. Dürüst durumda cevaplar $\mathbb{Z}/q\mathbb{Z}$ üzerindeki $s = k + x e$ doğrusunun üzerindedir ve anahtar bu doğrunun eğimidir. Bölümün girişindeki @fig:dsig-line, örneğin iki noktasını doğrunun üzerinde gösterir. Demek ki bir ispatlayıcı iki meydan okuma için hiçbir zaman aynı nonce'u kullanmamalıdır. Aynı hata Kısım 8.5 ve 8.6'nın imzalarını kırar.

`signatures` paketi üç hamleyi ve anahtar çıkarmayı gerçekleştirir. Testleri @ex:dsig-two-runs içindeki sayıları kontrol eder.

```go file=examples/C9/signatures/schnorr.go region=identify
// Commit returns the first message R = g^k for the nonce k.
func (gr Group) Commit(k *big.Int) *big.Int { return gr.Exp(gr.G, k) }

// Answer returns s = k + e x mod Q.
func (gr Group) Answer(x, k, e *big.Int) *big.Int {
    s := new(big.Int).Mul(e, x)
    s.Add(s, k)
    return s.Mod(s, gr.Q)
}

// Check reports whether g^s = R y^e mod P.
func (gr Group) Check(y, R, e, s *big.Int) bool {
    right := new(big.Int).Mul(R, gr.Exp(y, e))
    right.Mod(right, gr.P)
    return gr.Exp(gr.G, s).Cmp(right) == 0
}

// Extract returns x = (s1 - s2)/(e1 - e2) mod Q from two answers to one
// commitment. It needs e1 != e2 mod Q.
func (gr Group) Extract(e1, s1, e2, s2 *big.Int) *big.Int {
    num := new(big.Int).Sub(s1, s2)
    den := new(big.Int).Sub(e1, e2)
    den.Mod(den, gr.Q)
    num.Mul(num, new(big.Int).ModInverse(den, gr.Q))
    return num.Mod(num, gr.Q)
}
```

## Bir dinleyici ne görür

$x$ olmadan da herkes doğrulamadan geçen konuşma kayıtları üretebilir. $e \in \mathcal{C}$ ve $s \in \mathbb{Z}/q\mathbb{Z}$ değerlerini düzgün dağılımla çekin ve şunu alın:
$$ R = g^s \, y^{-e} . $$ {#eq:dsig-simulate}
O zaman $g^s = R \, y^e$ olur, bu yüzden doğrulayıcı kabul eder. Örneğin örnek grupta $e = 3$ ve $s = 500$, $R = 1616$ verir ve $4^{500} \bmod 2039 = 277 = 1616 \cdot 572^3 \bmod 2039$ olur.

Bu sahte konuşma kayıtlarının dağılımı tam olarak dürüst kayıtların dağılımıdır. Dürüst bir çalıştırmada $e$ düzgün dağılır; $s = k + e x$ de $\mathbb{Z}/q\mathbb{Z}$ üzerinde düzgün dağılır ve $e$'den bağımsızdır, çünkü $k$ düzgün dağılır ve $e$'den bağımsızdır. O zaman doğrulama gereğince $R = g^s y^{-e}$ olur. Demek ki iki durumda da $(e, s)$, $\mathcal{C} \times \mathbb{Z}/q\mathbb{Z}$ üzerinde düzgün dağılır ve $R$, $(e, s)$'nin aynı fonksiyonudur. Bir dinleyici, gördüğü bütün konuşma kayıtlarını yalnızca $y$'den, kendisi üretebilirdi. Kayıtlar ona yardım etmez.

Sahte konuşma kayıtları $e$'yi $R$'den önce gerektirir. Bu, meydan okumanın neden taahhütten sonra gelmesi gerektiğini gösterir. Meydan okumayı önceden bilen bir hileci, $R$'yi @eq:dsig-simulate ile hesaplar ve geçer. Meydan okumayı tahmin eden bir hileci $1/h$ olasılıkla geçer. Bir hileci bundan çok daha iyisini yapabilir mi? $\varepsilon$ olasılıkla geçtiğini varsayalım. Onu çalıştırın; geçerse, $R$'yi gönderdiği andan sonrasını yeni bir meydan okumayla yeniden çalıştırın. Farklı bir meydan okumayla ikinci kez geçerse @eq:dsig-extract $x$'i verir. Kısım 8.5, iki çalıştırmanın da farklı meydan okumalarla en az $\varepsilon (\varepsilon - 1/h)$ olasılıkla geçtiğini gösterir. Demek ki $1/h$'nin epey üzerinde bir olasılıkla geçen bir hileci, ayrık logaritmaları bulan bir algoritma verir. Simülasyonla birlikte bu, gruptaki ayrık logaritmalar zor olduğunda Schnorr'un protokolünün bir dinleyiciye karşı güvenli olduğunu gösterir (@exr:dsig-listener).

Simülasyon sıfır bilginin, iki cevaptan anahtar çıkarma da bir bilgi ispatının temel düşüncesidir. Bölüm 9, ikisini de bu biçimdeki protokoller için genel olarak inceler.

::: check chk:dsig-schnorr
1. @ex:dsig-two-runs içinde $e = 1$ meydan okumasının cevabı nedir? $4^{200} \bmod 2039 = 2020$ ile kontrol edin.
2. Özensiz bir ispatlayıcı $2$ ve $3$ meydan okumalarına tek bir taahhütle cevap veriyor. $x$, iki cevap cinsinden nedir?
3. @eq:dsig-simulate ile verilen sahte konuşma kayıtlarında önce meydan okuma seçilir. Bu, bir hilecinin gerçek bir doğrulayıcı karşısında geçmesini neden sağlamaz?
:::
