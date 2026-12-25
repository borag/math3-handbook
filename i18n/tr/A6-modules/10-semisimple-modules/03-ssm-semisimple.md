---
title: Yarı basit modüller
source: content/A6-modules/10-semisimple-modules/03-ssm-semisimple.md
source_hash: "b356332e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tek bir özelliğin üç biçimi

Bir vektör uzayı, bir tabanın doğrularının direkt toplamıdır. Her alt uzayın bir tümleyeni vardır ve her uzay doğruların toplamıdır. Herhangi bir halka üzerinde bu özelliklere sahip modüller yarı basit olanlardır.

::: definition def:ssm-semisimple-module (Yarı basit modül)
Bir sol $R$-modülü $M$ basit alt modüllerin toplamı ise $M$ modülüne **yarı basit modül** (semisimple module) denir: $M = \sum_{i \in I} S_i$ olacak biçimde basit alt modüllerden oluşan bir $(S_i)_{i \in I}$ ailesi vardır.
:::

::: lean def:ssm-semisimple-module
:::

Aile boş olabilir, bu yüzden $M = 0$ yarı basittir. Toplamın direkt olması gerekmez. $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ grubu, mertebesi $2$ olan üç alt grubunun toplamıdır. Bunlardan herhangi ikisinin toplamı zaten direkttir ve bütün gruba eşittir.

Ana teoremin ispatı bir lemmaya dayanır. Her eleman, sonlu sayıda $s_j \neq 0$ olmak üzere $n + \sum_j s_j$ biçiminde tek bir yolla yazılabiliyorsa, $N + \sum_{j \in J} S_j$ toplamı direkttir. Denk olarak, $0 = n + \sum_j s_j$ eşitliği yalnızca $n = 0$ ve bütün $s_j = 0$ için sağlanır.

::: lemma lem:ssm-complement (Toplam terimlerinden bir tümleyen) {lean="none: this library has a complement, but not one that is a sum of members of the family"}
$M = \sum_{i \in I} S_i$ olsun, burada $S_i$ basit alt modüllerdir, ve $N$, $M$'nin bir alt modülü olsun. O zaman şu eşitliği sağlayan bir $J \subseteq I$ alt kümesi vardır:
$$ M = N \oplus \bigoplus_{j \in J} S_j . $$ {#eq:ssm-complement}
:::

::: proof
$N + \sum_{j \in J} S_j$ toplamının direkt olduğu $J \subseteq I$ alt kümelerinin kümesi $P$ olsun ve $P$'yi içerme ile sıralayalım. $P$, $\varnothing$ kümesini içerir. $\mathcal{C}$, $P$'de bir zincir ve $U$ onun birleşimi olsun. $j_1, \dots, j_r \in U$ olmak üzere $0 = n + s_{j_1} + \dots + s_{j_r}$ bağıntısı sonlu sayıda indis içerir. Bu indislerin hepsi zincirin bir üyesinde birlikte bulunur ve orada toplam direkt olduğundan bütün terimler $0$'dır. Demek ki $U \in P$ ve $U$, $\mathcal{C}$'nin bir üst sınırıdır. Zorn lemması (@thm:fld-zorn) gereğince $P$'nin bir maksimal elemanı $J$ vardır.

$Q = N \oplus \bigoplus_{j \in J} S_j$ olsun. $i \in I$ için $S_i \cap Q$, basit $S_i$ modülünün bir alt modülüdür, dolayısıyla $0$ ya da $S_i$'dir. $0$ ise $i \notin J$ olur ve $N$, $j \in J$ için $S_j$'ler ve $S_i$'nin toplamı direkttir. Gerçekten, $q \in Q$ için $0 = q + s_i$ eşitliğinden $s_i = -q \in Q \cap S_i = 0$ bulunur, yani $q = 0$ olur. Sonra $Q$ toplamı direkt olduğundan bütün terimler $0$'dır. O zaman $J \cup \{i\} \in P$ olur ve bu, $J$'nin seçimiyle çelişir. Demek ki her $i$ için $S_i \subseteq Q$ ve $Q = M$.
:::

@fig:ssm-complement içindeki resim, ispatı $k^2$ düzleminde gösterir. Bu düzlem, $k$ cismi üzerinde yarı basit bir modüldür ve basit alt modülleri doğrulardır.

::: figure fig:ssm-complement {fig=a6-ssm-complement width=0.95}
@lem:ssm-complement ispatının $M = k^2 = S_1 + S_2 + S_3$ içindeki gösterimi; burada $N$ bir doğrudur. Solda: $N$ ve üç doğru $S_i$. Ortada: $N \cap S_1 = 0$ olduğundan $S_1$ eklenir ve $N \oplus S_1$ bütün düzlemdir. Sağda: $S_2$ ve $S_3$ zaten $N \oplus S_1$ içindedir, bu yüzden $J = \{1\}$ maksimaldir ve $S_1$, $N$'nin bir tümleyenidir.
:::

::: theorem thm:ssm-equivalent (Yarı basitliğin üç biçimi)
Bir sol $R$-modülü $M$ için aşağıdakiler denktir.

1. $M$, basit alt modüllerin toplamıdır.
2. $M$, basit alt modüllerin direkt toplamıdır.
3. $M$'nin her $N$ alt modülünün bir tümleyeni vardır: $M = N \oplus N'$ olacak biçimde bir $N'$ alt modülü.
:::

::: proof
1'den 2 çıkar. @lem:ssm-complement lemmasını $N = 0$ ile kullanın.

2'den 1 çıkar. Direkt toplam bir toplamdır.

1'den 3 çıkar. @lem:ssm-complement gereğince $N' = \bigoplus_{j \in J} S_j$ bir tümleyendir.

3'ten 1 çıkar. Önce, 3 özelliği $M$'nin her $L$ alt modülüne geçer. $K \subseteq L$ bir alt modül ve $M = K \oplus C$ olsun. Her $x \in L$ için $x = a + c$ yazılır, burada $a \in K$, $c \in C$ ve $c = x - a \in L$. Böylece $L = K \oplus (L \cap C)$ olur.

İkinci olarak, 3'ü sağlayan $L \neq 0$ modülünün bir basit alt modülü vardır. $x \in L$ sıfırdan farklı olsun. @cor:ssm-simple-quotient gereğince $Rx$'in, $Rx/K$ basit olacak biçimde bir $K$ alt modülü vardır. Birinci adımdan $Rx = K \oplus K'$ olur ve $K' \cong Rx/K$, $L$'nin basit bir alt modülüdür.

Şimdi $N$, $M$'nin bütün basit alt modüllerinin toplamı ve $M = N \oplus N'$ olsun. $N' \neq 0$ ise ikinci adım gereğince bir basit alt modülü vardır. Bu alt modül hem $N$'de hem $N'$'de bulunur, oysa bunların kesişimi $0$'dır. Bu imkânsızdır, dolayısıyla $N' = 0$ ve $M = N$.
:::

::: lean thm:ssm-equivalent
:::

Bir bölme halkası $D$ üzerindeki bir $V$ vektör uzayı için $Dv$ doğruları basittir ve $V$ bunların toplamıdır. Bu yüzden teorem, $V$'nin bir tabanını verir: direkt toplamın her doğrusundan sıfırdan farklı bir vektör. $N$, bağımsız bir ailenin gerdiği uzay olursa @lem:ssm-complement aileyi bir tabana genişletir. Bu, @thm:fld-basis-exists içindeki argümandır, şimdi bir bölme halkası üzerinde.

## Örnekler ve kararlılık

$\mathbb{Z}/6 = \mathbb{Z}/2 \oplus \mathbb{Z}/3$ grubu yarı basittir. $\mathbb{Z}/4$ grubu yarı basit değildir: tek basit alt modülü $2\mathbb{Z}/4$'tür (@fig:ssm-simple), dolayısıyla basit alt modüllerinin toplamı $\mathbb{Z}/4$'ün tamamı değildir. Üçüncü biçimde ise $2\mathbb{Z}/4$ alt modülünün tümleyeni yoktur. $\mathbb{Z}$ grubu yarı basit değildir, çünkü hiç basit alt modülü yoktur (@pit:ssm-no-simple-quotient).

::: example ex:ssm-infinite-sum (Bütün asallar üzerinde bir toplam ve bir çarpım)
Bütün $p$ asalları üzerinden $M = \bigoplus_p \mathbb{Z}/p$ ve $P = \prod_p \mathbb{Z}/p$ olsun. $M$ toplamı tanım gereği yarı basittir ve sonlu üreteçli değildir. $P$ çarpımı, $M$'yi yalnızca sonlu sayıda terimi sıfırdan farklı olan diziler olarak içerir. $P$'nin $u = (1, 1, 1, \dots)$ elemanının mertebesi sonsuzdur, çünkü $p > n$ olan bir asalın yerinde $nu$, $0$ değildir. Dolayısıyla $\mathbb{Z}u \cong \mathbb{Z}$, $P$ içinde yer alır. Yarı basit bir modülün alt modülü yarı basittir (aşağıda @prop:ssm-sub-quotient), $\mathbb{Z}$ ise değildir, bu yüzden $P$ yarı basit değildir. Burada $P$'nin basit alt modülleri, kendi yerlerindeki $\mathbb{Z}/p$'lerdir ve toplamları $P$ değil, $M$'dir.
:::

::: proposition prop:ssm-sub-quotient (Alt modüller, bölüm modülleri ve toplamlar)
Yarı basit modüllerin alt modülleri, bölüm modülleri ve direkt toplamları yarı basittir.
:::

::: proof
$M = \sum_i S_i$ yarı basit ve $f : M \to M'$ örten bir homomorfizma olsun. O zaman $M' = \sum_i f(S_i)$ olur. $f$'nin $S_i$ üzerindeki çekirdeği $0$ ya da $S_i$'dir, dolayısıyla $f(S_i)$ basit ya da $0$'dır. Demek ki $M'$, basit alt modüllerin toplamıdır. Bu, bölüm modüllerini kapsar. Bir $N$ alt modülünün @thm:ssm-equivalent gereğince bir $N'$ tümleyeni vardır ve $N \cong M/N'$ bir bölüm modülüdür. Basit alt modüllerin toplamı olan modüllerin direkt toplamı da basit alt modüllerin toplamıdır.
:::

::: lean prop:ssm-sub-quotient
:::

::: check chk:ssm-semisimple
1. $\mathbb{Z}/30$ yarı basit mi? $\mathbb{Z}/12$ yarı basit mi?
2. $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ içinde $\mathbb{Z}/2 \oplus 0$'ın iki farklı tümleyenini bulun.
3. $\mathbb{Q}$, yarı basit bir $\mathbb{Z}$-modülü müdür?
:::
