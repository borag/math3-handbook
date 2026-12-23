---
title: Post eşleme problemi
source: content/F5-computability/07-reductions/04-rice-pcp.md
source_hash: "60e27a45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki problemler programlarla ilgiliydi. Post, 1946'da hiçbir makineden söz etmeyen, dominolu bir bulmaca olan karar verilemez bir problem buldu. Bu problem, kelimeler ve gramerler hakkındaki problemlerin karar verilemez olduğunu gösteren ispatların olağan başlangıç noktası oldu.

::: definition def:rice-pcp (Post eşleme problemi)
$\Sigma$ sonlu bir alfabe olsun.

1. Bir *örnek*, $\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$ biçiminde sonlu bir domino listesidir. Her domino, $\Sigma$ üzerinde bir üst kelime $t_i$ ve bir alt kelime $b_i$ olmak üzere bir kelime ikilisidir.
2. Bir *eşleşme*, $\{ 1, \dots, k \}$ kümesinden sayıların, tekrarlara izin verilen, boş olmayan bir $i_1, \dots, i_n$ dizisidir ve $t_{i_1} t_{i_2} \cdots t_{i_n} = b_{i_1} b_{i_2} \cdots b_{i_n}$ eşitliğini sağlar.
3. **Post eşleme problemi** (Post correspondence problem), bir örnek için eşleşmesi olup olmadığını sorar. *Değiştirilmiş problem*, $i_1 = 1$ olan bir eşleşmesi olup olmadığını sorar.
:::

::: lean def:rice-pcp
:::

@fig:rice-pcp dört dominolu bir örneği ve onun $1, 2, 3, 1, 4$ eşleşmesini gösteriyor. Dördüncü domino olmadan eşleşme yoktur. Bir eşleşme $i$ numaralı dominoyu $n_i$ kez kullansın. Üstteki ve alttaki $b$ harflerini saymak $n_2 = n_1$ verir, $c$ harflerini saymak $n_3 = n_2$ verir, $a$ harflerini saymak ise $n_1 + n_3 = n_1 + n_2 + n_3$ verir. Böylece $n_2 = 0$ olur, sonra $n_1 = n_3 = 0$ olur ve eşleşme boştur. Oysa bir eşleşme boş olamaz.

::: figure fig:rice-pcp {fig=f5-rice-pcp width=1.0}
Üstte dört dominolu bir örnek. Altta onun $1, 2, 3, 1, 4$ eşleşmesi: üst kelimeler ve alt kelimelerin ikisi de $abcaaabc$ kelimesini yazar. Noktalı çizgiler iki kelimede aynı yerdeki harfleri birleştirir.
:::

Eşleşme arayışı tek bir durum tutar: uzun kelimenin, kısa kelimenin henüz ulaşmadığı kısmı. Bir domino, kelimeleri bu kısımla uyuşuyorsa eklenebilir.

::: algorithm alg:rice-pcp-search (Eşleşme arayışı)
1. girdi: $\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$ dominoları, domino sayısı için $N$ sınırı ve bir durumun uzunluğu için $L$ sınırı
2. bir durum, bir $r$ kelimesi ve $r$ kadar ileride olan bir taraftır (üst ya da alt); boş durumdan başlayın
3. $n = 1, \dots, N$ için: son turdaki her durum ve her $i$ dominosu için $t_i$ ile $b_i$'yi ekleyin, iki kelimeyi karşılaştırın ve ikisinin de harfi olduğu yerde farklılarsa sonucu atın
4. sonuç boş durumsa, ona götüren eşleşmeyi döndürün; değilse uzunluğu en çok $L$ ise ve yeniyse saklayın
5. “sınırlar içinde eşleşme bulunamadı” döndürün
:::

Go dilindeki `Search` fonksiyonu @alg:rice-pcp-search algoritmasını uygular. Sınırlar olmadan, ancak ve ancak eşleşme varsa bir eşleşme döndürür, yoksa sonsuza dek çalışabilir. Böylece eşleşmesi olan örnekler kümesi, Bölüm 8'deki anlamda listelenebilirdir. Aşağıdaki teorem de örnekten hesaplanan hiçbir sınırın aramanın yerini tutamayacağını gösterir. Bir özel durumda problem kolaydır.

::: proposition prop:rice-pcp-unary (Tek harf)
Her dominonun kelimeleri $\{ a \}$ üzerinde olsun, yani domino $\frac{a^{p_i}}{a^{q_i}}$ olsun. Bu örneğin bir eşleşmesi, ancak ve ancak bir $i$ için $p_i = q_i$ ise ya da bir $i$ ve bir $j$ için $p_i > q_i$ ve $p_j < q_j$ ise vardır. Böylece tek harfli problem karar verilebilirdir.
:::

::: proof
$p_i = q_i$ olan bir domino tek başına bir eşleşmedir. $p_i > q_i$ ve $p_j < q_j$ ise $i$ dominosunu $q_j - p_j$ kez ve $j$ dominosunu $p_i - q_i$ kez, herhangi bir sırayla alın. Üst, alttan $(q_j - p_j)(p_i - q_i) + (p_i - q_i)(p_j - q_j) = 0$ harf daha uzundur ve tek harf üzerindeki aynı uzunlukta iki kelime eşittir. İkisi de sağlanmıyorsa, ya her $i$ için $p_i > q_i$ ya da her $i$ için $p_i < q_i$ olur. Bu durumda her dizinin üstü altından daha uzun ya da daha kısadır.
:::

::: lean prop:rice-pcp-unary
:::

## Bir makinenin örneği

$M$ bir Turing makinesi olsun ve satırı olmayan bir $h$ durumu bulunsun. $w$ de bir girdi olsun. $M$'nin durumları, şerit simgeleri ve $\#$ harfi birbirinden farklı harfler olmalıdır. Bir $u\,q\,v$ konfigürasyonu bir kelimedir ve $M$'nin $w$ üzerindeki çalışması, konfigürasyonlarının $\# C_0 \# C_1 \# C_2 \# \cdots$ kelimesidir. $D_{M, w}$ örneği, bir eşleşmenin iki kelimesinin bu çalışmayı yazmasını sağlar. Üst kelime, alt kelimenin bir konfigürasyon gerisindedir. Dominoları şunlardır:

1. ilk domino $\frac{\#}{\# q_0 w \#}$ ($w$ boşsa $w = \sqcup$ alınır);
2. her şerit simgesi $a$ için $\frac{a}{a}$ ile $\frac{\#}{\#}$ ve $\frac{\#}{\sqcup \#}$. Bunlar bir konfigürasyonu kopyalar ve sağ ucuna bir boşluk ekleyebilir;
3. her $q, a \mapsto b, \mathrm{R}, p$ satırı için $\frac{q a}{b p}$ dominosu;
4. her $q, a \mapsto b, \mathrm{L}, p$ satırı için, her şerit simgesi $c$ ile $\frac{c q a}{p c b}$ dominoları ve $\frac{\# q a}{\# p \sqcup b}$;
5. her şerit simgesi $a$ için $\frac{a h}{h}$ ve $\frac{h a}{h}$ ile son domino $\frac{h \# \#}{\#}$.

Madde 3 ve 4'teki dominolar kafada bir adım atar, madde 2'dekiler geri kalanı kopyalar. Alt kelime $h$'ye ulaştığında madde 5'teki dominolar üstün yetişmesini sağlar: şeridi harf harf yerler ve son domino eşleşmeyi kapatır. Go dilindeki `FromTM` fonksiyonu örneği kurar. Madde 3-5'e ait kısmı aşağıdadır.

```go file=examples/F5/reduce/pcp.go region=fromtm
for _, k := range keys {
    q, a, act := letter(k.State), k.Sym, m.Delta[k]
    p, b := letter(act.Next), act.Write
    if act.Move == tm.R {
        inst = append(inst, Domino{s(q, a), s(b, p)})
        continue
    }
    for _, c := range g {
        inst = append(inst, Domino{s(c, q, a), s(p, c, b)})
    }
    inst = append(inst, Domino{s('#', q, a), s('#', p, tm.Blank, b)})
}
for _, a := range g {
    inst = append(inst, Domino{s(a, h), s(h)}, Domino{s(h, a), s(h)})
}
inst = append(inst, Domino{s(h, '#', '#'), "#"})
```

::: lemma lem:rice-pcp-run (Eşleşmeler çalışmaları yazar) {lean="none: the proof needs the coding of machine runs by dominoes, and it is long"}
$D_{M, w}$ örneğinin ilk dominosuyla başlayan bir eşleşmesi ancak ve ancak $M$'nin $w$ üzerindeki çalışması $h$ durumuna giriyorsa vardır.
:::

::: proof
Çalışma $t$ adım sonra $h$'ye girsin ve $C_0, \dots, C_t$ konfigürasyonlarından geçsin. İlk dominoyla başlayın. Her $k < t$ için, üstleri $C_k$ konfigürasyonunu ve ondan sonraki $\#$ harfini kopyalayan dominolar ekleyin. Bunlar, kafadan uzaktaki her harf için $\frac{a}{a}$ ve kafada kullanılan satırın dominosudur. Sonda $\frac{\#}{\#}$ gelir, kafa kelimenin sonunu aşarsa $\frac{\#}{\sqcup \#}$ gelir. $\frac{\# q a}{\# p \sqcup b}$ dominosu ise bir önceki turun $\frac{\#}{\#}$ kopyası yerine, $C_k$'dan önceki $\#$ harfini de alır. Alt kelimeler $C_{k + 1} \#$ yazar. Şimdi alt kelime üstten $C_t \#$ kadar ileridedir. $C_t \#$ kelimesini yeniden kopyalayın, ama bir kopya yerine madde 5'teki bir dominoyu kullanın. Bu, $h$'nin yanındaki bir harfi götürür ve alt kelime, kısalmış $C_t \#$ kadar ileride olur. Alt kelime $h \#$ kadar ileri olana dek tekrarlayın ve $\frac{h \# \#}{\#}$ dominosunu ekleyin.

Tersine, ilk dominoyla başlayan bir eşleşme alın ve üstü ile altının yazdığı kelimeye $x$ deyin. Madde 1-4'teki her dominonun alt kelimesi en az üst kelimesi kadar uzundur, ilk dominonunki ise daha uzundur. Bu yüzden eşleşme, üstünde $h$ olan, madde 5'teki bir dominoyu kullanır ve $x$ içinde $h$ bulunur. $x$'i $\#$ harflerinden bloklara kesin. Üst kelime alt kelimenin bir blok gerisinden gider. Bir blokta $h$ olmasın ve tek bir $q$ durumu bulunsun. Hiçbir domino $q$'yu kopyalamaz. Bu yüzden üstleri bloğu yazan dominolar şunlardır: kopyalar, $q$'da, yanındaki harflerle belirlenen, madde 3 ya da 4'teki bir domino ve sonda $\frac{\#}{\#}$, $\frac{\#}{\sqcup \#}$ ya da ilk domino. Altları bloktan sonraki konfigürasyonu yazar, sağ uca belki bir boşluk eklenmiştir. İlk domino kullanılmışsa sonra $q_0 w$ bloğu gelir. Tümevarımla, $h$ içeren ilk bloğa kadar $x$'in her bloğu, $M$'nin $w$ üzerindeki çalışmasının bir konfigürasyonudur. Böylece çalışma $h$'ye girer.
:::

@fig:rice-pcp-from-tm, $A, \sqcup \mapsto 1, \mathrm{R}, B$, $A, 1 \mapsto 1, \mathrm{L}, B$, $B, \sqcup \mapsto 1, \mathrm{L}, A$ ve $B, 1 \mapsto 1, \mathrm{R}, H$ satırlarına sahip $\mathrm{BB}_2$ meşgul kunduzunun örneğini çiziyor. Örnekte $18$ domino var. `Search` onun en kısa eşleşmesini bulur: $35$ domino ve $50$ harfli bir kelime.

::: figure fig:rice-pcp-from-tm {fig=f5-rice-pcp-from-tm width=1.0}
İki durumlu ($A$ ve $B$) ve durma durumu $H$ olan meşgul kunduz için boş şerit üzerinde $D_{M, w}$ örneği. Üstte $18$ dominosu. Altta eşleşmesinin kelimesi, $\#$ harflerinden bloklara kesilmiş: çalışmanın konfigürasyonları $A \sqcup$, $1 B \sqcup$, $A 1 1$ ve böyle devam eder, sonra $11H11$ şeridi harf harf yenir.
:::

## Karar verilemezlik

Değiştirilmiş problemden çıkmak için harflerin arasına bir $\star$ harfi ekleyin. $x = x_1 \cdots x_n$ kelimesi için ${\star}x = \star x_1 \star x_2 \cdots \star x_n$ ve $x{\star} = x_1 \star x_2 \star \cdots x_n \star$ yazın.

::: algorithm alg:rice-tm-to-pcp (Değiştirilmiş problemden probleme)
1. girdi: $\star$ ve $\$$ içermeyen bir alfabe üzerinde, boş olmayan kelimelerden oluşan, değiştirilmiş problemin bir $\frac{t_1}{b_1}, \dots, \frac{t_k}{b_k}$ örneği
2. şu dominoları çıktı olarak verin: $\frac{{\star}t_1}{\star b_1{\star}}$, sonra $i = 1, \dots, k$ için $\frac{{\star}t_i}{b_i{\star}}$, sonra $\frac{\star \$}{\$}$
:::

Hiçbir kelime boş olmadığından, iki kelimesi aynı harfle başlayan tek yeni domino ilk dominodur, bu yüzden her eşleşme onunla başlar. İki kelimesi aynı harfle biten tek domino sonuncudur. Eski örneğin $1$ numaralı dominodan başlayan bir eşleşmesi, yeni örneğin ilk yeni dominoyla başlayıp son dominoyla biten bir eşleşmesini verir. Tersine, yeni örneğin bir eşleşmesini ilk $\$$ harfinden sonra kesin ve $\star$ ile $\$$ harflerini silin. Geriye kalan, eski örneğin $1$ numaralı dominodan başlayan bir eşleşmesidir. Go dilindeki `ToPCP` fonksiyonu yeni örneği kurar. $D_{M, w}$ dominolarının kelimeleri boş değildir. $\mathrm{BB}_2$ için yeni örnekte $20$ domino vardır ve `Search`, $14\,133$ durumdan sonra $36$ dominolu ve $102$ harfli bir eşleşme bulur.

::: theorem thm:rice-pcp (Post) {lean="none: the proof needs the coding of machine runs by dominoes, which this library has not stated yet"}
$K \le_m \mathrm{PCP}$ olur. Burada $\mathrm{PCP}$, eşleşmesi olan örneklerin kodlarının kümesidir. Böylece Post eşleme problemi karar verilemezdir ve değiştirilmiş problem de öyledir.
:::

::: proof
$\psi(e) \simeq \Phi(e, e)$ fonksiyonu kısmi hesaplanabilirdir ve tanım kümesi $K$'dır. @thm:turm-simulates-regm gereğince onu bir Turing makinesi $M_K$ hesaplar. Yani $M_K$, $1^e$ girdisinde ancak ve ancak $e \in K$ ise durur. $M_K$'yı yalnızca satırı olmayan bir $h$ durumunda duracak biçimde değiştirin. Bu, @thm:halt-busy-beaver ispatındaki değişikliğin daha basit bir biçimidir: eksik her $q, a$ satırı $q, a \mapsto a, \mathrm{R}, h$ olur. $e \mapsto D_{M_K, 1^e}$ dönüşümü hesaplanabilirdir, çünkü sabit bir domino listesini ve $1^e$ kelimesini yazar. @lem:rice-pcp-run gereğince bu dönüşüm $K$'yı değiştirilmiş probleme indirger. @alg:rice-tm-to-pcp ile bileşkesi $K$'yı $\mathrm{PCP}$'ye indirger.
:::

::: check chk:rice-pcp
1. $\frac{ab}{a}, \frac{b}{bb}$ dominolarının bir eşleşmesini bulun ya da eşleşme olmadığını gösterin. Aynısını $\frac{a}{ab}, \frac{bb}{b}$ için yapın.
2. $A 1 1 \to B \sqcup 1 1$ adımı için eşleşme meşgul kunduz örneğinin hangi dominolarını kullanır?
3. $\frac{\#}{\sqcup \#}$ dominosu, bir eşleşmenin yazdığı çalışmayı neden değiştirmez?
:::
