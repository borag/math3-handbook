---
title: Azalan zincir koşulu
source: content/A4-rings/11-noetherian-rings/08-noeth-artinian.md
source_hash: "a9a206ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Artin halkaları

Zincir koşulunu tersine çevirin.

::: definition def:noeth-artinian (Artin halkası)
Her azalan ideal zinciri $I_1 \supseteq I_2 \supseteq I_3 \supseteq \cdots$ duruyorsa, yani her $m \geq n$ için $I_m = I_n$ olacak şekilde bir $n$ varsa, $R$ halkasına **Artin halkası** (Artinian ring) denir. Her azalan alt modül zinciri duruyorsa bir modüle *Artin modülü* denir.
:::

::: lean def:noeth-artinian
:::

Tam sayılar Noether halkasıdır ve Artin halkası değildir. Şu zincir
$$ 2\mathbb{Z} \supsetneq 4\mathbb{Z} \supsetneq 8\mathbb{Z} \supsetneq 16\mathbb{Z} \supsetneq \cdots $$
@fig:noeth-artinian içindeki resimde görüldüğü gibi hiç durmaz. Zincirdeki her idealin bir öncekindeki indeksi $2$'dir. Her $p$ asalı, $p^k \mathbb{Z}$ ile böyle bir zincir verir.

::: figure fig:noeth-artinian {fig=a4-noeth-artinian width=0.85}
$\mathbb{Z}$ içindeki $2\mathbb{Z} \supsetneq 4\mathbb{Z} \supsetneq 8\mathbb{Z} \supsetneq 16\mathbb{Z}$ azalan zinciri; her satırda $0$ ile $32$ arasındaki tam sayılar yer alır. $k$. satır $2^k$'nin katlarını işaretler ve üstteki satırın işaretlerinin yarısını taşır. Zincir $32\mathbb{Z}$, $64\mathbb{Z}$ ve böyle devam eder, hiç durmaz.
:::

Aynı gerekçe, cisim olmayan her tamlık bölgesinde işe yarar.

::: proposition prop:noeth-artinian-domain (Artin tamlık bölgesi bir cisimdir)
$R$ bir Artin tamlık bölgesi olsun. O zaman $R$ bir cisimdir.
:::

::: proof
$a \in R$ sıfırdan farklı olsun. $(a) \supseteq (a^2) \supseteq (a^3) \supseteq \cdots$ zinciri durur, yani bir $n$ için $(a^n) = (a^{n+1})$ olur. O zaman bir $r \in R$ için $a^n = r a^{n+1}$ ve $a^n (1 - ra) = 0$ olur. $R$ bir tamlık bölgesi ve $a^n \neq 0$ olduğundan $ra = 1$ buluruz. Yani $a$ tersinirdir.
:::

::: lean prop:noeth-artinian-domain
:::

Bir Artin halkasının $R/I$ bölüm halkası, @thm:rquo-correspondence ile verilen karşılık sayesinde, @prop:noeth-quotient önermesindeki gibi Artin halkasıdır. $P$, bir Artin halkası $R$'nin asal ideali ise $R/P$ bir Artin tamlık bölgesidir, dolayısıyla bir cisimdir. Yani bir Artin halkasında her asal ideal maksimaldir.

## Örnekler

::: proposition prop:noeth-artinian-examples (Sonlu ve sonlu boyutlu halkalar)
1. Her sonlu halka hem Artin hem Noether halkasıdır.
2. $F$ bir cisim olsun, $R$ de $F$'yi alt halka olarak içeren ve $F$ üzerinde vektör uzayı olarak sonlu boyutu olan bir halka olsun. O zaman $R$ hem Artin hem Noether halkasıdır. Özel olarak, $F[x]$ içindeki sıfırdan farklı her $f$ için $F[x]/(f)$ hem Artin hem Noether halkasıdır.
:::

::: proof
1. Sonlu bir halkanın kesin bir ideal zincirinde eleman sayısı her adımda değişir. Bu yüzden iki yönde de kesin bir zincirin adım sayısı $|R|$'den azdır.
2. $R$'nin her ideali, $F \subseteq R$ cisminin elemanlarıyla çarpma altında kapalı olduğu için $F$ üzerinde bir alt uzaydır. Alt uzaylar arasındaki kesin bir kapsama boyutu değiştirir. Bu yüzden iki yönde de kesin bir zincirin en çok $\dim_F R$ adımı vardır. $F[x]/(f)$ halkasının $F$ üzerindeki boyutu $\deg f$'dir.
:::

::: lean prop:noeth-artinian-examples
:::

Böylece $n \geq 1$ için $\mathbb{Z}/n$, cisimler, $F[x]/(x^2)$ ve $\mathbb{C}[x, y]/(x^2, y^3)$ Artin halkalarıdır. $F[x]$ Artin halkası değildir, çünkü $(x) \supsetneq (x^2) \supsetneq \cdots$ hiç durmaz.

Her örnekte Artin halkası aynı zamanda Noether halkasıdır. Bu bir teoremdir: bu bölümdeki gibi değişmeli ve $1$ elemanlı bir Artin halkası Noether halkasıdır. A7 bunu, bu halkaların her birinin tek bir asal ideali olan Artin halkalarının sonlu çarpımları olarak betimlenmesiyle birlikte ispatlar.

::: pitfall pit:noeth-pruefer (Artin modülleri Noether modülü olmak zorunda değildir)
Teorem halkalar hakkındadır ve modüller için geçersizdir. $p$ bir asal olsun, $M$ de $\mathbb{Z}$-modülü $\mathbb{Z}[\tfrac1p]/\mathbb{Z}$ olsun. Elemanları $a/p^k$ kesirlerinin sınıflarıdır. $M_k$, $1/p^k$'nin katlarının sınıflarından oluşan alt modül olsun; bu, mertebesi $p^k$ olan bir devirli gruptur. Bir $N$ alt modülü, $p \nmid a$ olan $a/p^k$ sınıfını içeriyorsa, $ua \equiv 1 \pmod{p^k}$ olacak şekilde bir $u$ seçin. O zaman $u \cdot a/p^k$, $1/p^k$ artı bir tam sayıdır, dolayısıyla $N \supseteq M_k$ olur. $N$'nin elemanlarının $k$ üsleri için bir sınır yoksa $N = M$ olur. Aksi durumda en büyük $k$ için $N = M_k$ olur. Yani $M$'nin alt modülleri $M$ ve $M_k$'lerdir:
$$ 0 = M_0 \subsetneq M_1 \subsetneq M_2 \subsetneq \cdots \subsetneq M . $$
Bunların azalan bir zinciri durmak zorundadır, $M_k$'lerin artan zinciri ise durmaz. Yani $M$ Artin modülüdür ve Noether modülü değildir.
:::

::: check chk:noeth-artinian
1. $\mathbb{Z}/12$ halkasında mümkün olduğunca uzun, kesin bir ideal zinciri bulun.
2. $\mathbb{Q}$, $\mathbb{Z}[x]$, $\mathbb{Z}/8 \times \mathbb{Z}/9$ ve $\mathbb{Q}[x]/(x^3)$ halkalarından hangileri Artin halkasıdır?
3. $\mathbb{Q}[x]/(x^2(x - 1))$ halkasının asal ideallerini bulun ve bunların maksimal olduğunu kontrol edin.
:::
