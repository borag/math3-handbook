---
title: Yerel özellikler
source: content/A6-modules/07-injective-flat/06-injf-local.md
source_hash: "c048b419"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir seferde bir asal

Sonlu bir değişmeli $A$ grubu, $A_{(p)}$ yerelleştirmelerinin direkt toplamıdır. Bu yüzden ancak ve ancak her $A_{(p)}$ sıfır ise $A = 0$ olur. $A = \mathbb{Z}/60$ için yerelleştirmeler $2$, $3$ ve $5$ asallarında sırasıyla $\mathbb{Z}/4$, $\mathbb{Z}/3$ ve $\mathbb{Z}/5$'tir. Diğer asallarda yerelleştirme $0$'dır. $\mathbb{Q}/\mathbb{Z}$ için $p$ asalındaki yerelleştirme $\mathbb{Z}(p^\infty)$'dir (@exr:injf-local-groups). @fig:injf-local ikisini de gösterir.

Dönüşümler de aynı biçimde kontrol edilebilir. $f: \mathbb{Z} \to \mathbb{Z}$, $x \mapsto 2x$ olsun. $p \neq 2$ asalında $f_{(p)}$, $\mathbb{Z}_{(p)}$ üzerinde $2$ ile çarpmadır ve $2$ orada tersinir olduğu için birebir ve örtendir. $p = 2$ için $f_{(2)}$ birebirdir ama örten değildir, çünkü $1 \notin 2\mathbb{Z}_{(2)}$. Demek ki $f$ birebirdir, örten değildir ve örten olmamasının nedeni $2$ asalıdır.

::: figure fig:injf-local {fig=a6-injf-local width=0.95}
Bir seferde bir asalda görülen iki değişmeli grup. $2, 3, 5, 7, 11$ asalları bir doğru üzerinde işaretlenmiştir. Her asalın üstünde $\mathbb{Z}/60$ grubunun orada yerelleştirilmişi vardır: $\mathbb{Z}/4$, $\mathbb{Z}/3$, $\mathbb{Z}/5$, $7$ ve $11$ için ise $0$. Her asalın altında $\mathbb{Q}/\mathbb{Z}$ grubunun yerelleştirilmişi, yani Prüfer grubu $\mathbb{Z}(p^\infty)$ vardır.
:::

Bir $\mathfrak{m}$ maksimal ideali ve bir $f: M \to N$ dönüşümü için $f_{\mathfrak{m}}: M_{\mathfrak{m}} \to N_{\mathfrak{m}}$ dönüşümünü $(R \setminus \mathfrak{m})^{-1} f$ olarak yazın, yani $f_{\mathfrak{m}}(x/s) = f(x)/s$.

::: theorem thm:injf-local-global (Yerelden globale)
$R$ değişmeli bir halka ve $M$ bir $R$-modül olsun.

1. $R$'nin her $\mathfrak{m}$ maksimal ideali için $M_{\mathfrak{m}} = 0$ ise $M = 0$'dır.
2. Bir $f: M \to N$ doğrusal dönüşümü ancak ve ancak her $\mathfrak{m}$ maksimal ideali için $f_{\mathfrak{m}}$ birebir ise birebirdir. Bu dönüşüm ancak ve ancak her $\mathfrak{m}$ için $f_{\mathfrak{m}}$ örten ise örtendir.
:::

::: proof
1. $x \in M$ ve $x \neq 0$ olsun. $I = \{r \in R : rx = 0\}$ kümesi bir idealdir ve $1 \notin I$'dir. @prop:rquo-maximal-exists gereğince $I$ bir $\mathfrak{m}$ maksimal idealinin içinde yer alır. $M_{\mathfrak{m}}$ içinde $x/1 = 0$ ise bir $u \notin \mathfrak{m}$ için $ux = 0$ olur. Ama o zaman $u \in I \subseteq \mathfrak{m}$ olur ve bu mümkün değildir. Demek ki $x/1 \neq 0$ ve $M_{\mathfrak{m}} \neq 0$'dır.

2. $K = \ker f$ olsun. $0 \to K \to M \xrightarrow{f} N$ dizisi tamdır. Bu yüzden @prop:injf-localization-exact gereğince $0 \to K_{\mathfrak{m}} \to M_{\mathfrak{m}} \to N_{\mathfrak{m}}$ dizisi de tamdır ve $\ker f_{\mathfrak{m}} \cong K_{\mathfrak{m}}$'dir. $f$ birebir ise $K = 0$ olur ve her $K_{\mathfrak{m}} = 0$ olur. Her $f_{\mathfrak{m}}$ birebir ise her $K_{\mathfrak{m}} = 0$ olur ve 1. madde gereğince $K = 0$'dır. Örten dönüşümler için $C = N/f(M)$ olsun. $M \to N \to C \to 0$ tam dizisi $M_{\mathfrak{m}} \to N_{\mathfrak{m}} \to C_{\mathfrak{m}} \to 0$ tam dizisini verir. Bu yüzden $f_{\mathfrak{m}}$ ancak ve ancak $C_{\mathfrak{m}} = 0$ ise örtendir. İspatı, daha önceki gibi 1. madde tamamlar.
:::

::: lean thm:injf-local-global
:::

$\mathbb{Z}$'nin maksimal idealleri $p\mathbb{Z}$ idealleridir. Bu yüzden her $A_{(p)}$ için $A_{(p)} = 0$ ise bir değişmeli grup $0$'dır. Değişmeli gruplar arasındaki bir homomorfizma da her asalda birebir ya da örten ise birebir ya da örtendir. Tek bir asal yetmez: $\mathbb{Z}/3$ için $(\mathbb{Z}/3)_{(2)} = 0$'dır.

Modüllerin ya da dönüşümlerin bir özelliği, ancak ve ancak her maksimal idealde sağlandığında sağlanıyorsa, bu özelliğe yerel denir. Teorem, $0$ olmanın, birebir olmanın ve örten olmanın yerel olduğunu söyler. Düzlük de yereldir ve @exr:injf-flat-local bunu değişmeli gruplar için ispatlar. $R_{\mathfrak{m}}$ halkasının, tıpkı $\mathbb{Z}_{(p)}$ gibi, tek bir maksimal ideali vardır (@prop:idom-local). Tersinir olmayan elemanları $a \in \mathfrak{m}$ olan $a/s$ kesirleridir ve bunlar bir ideal oluşturur. Bölüm 9 bu tür halkalara yerel halka adını verir ve onların üzerindeki modülleri inceler. Yerel bir özellik, modüllerin daha kolay ele alındığı yerel halkalar üzerinde kontrol edilebilir.

::: check chk:injf-local
1. $f: \mathbb{Z}/12 \to \mathbb{Z}/12$, $x \mapsto 2x$ için $f_{(p)}$'nin birebir olmadığı $p$ asallarını bulun.
2. $M = \bigoplus_p \mathbb{Z}/p$ olsun, toplam bütün asallar üzerinden alınır. Bir $q$ asalı için $M_{(q)}$'yi bulun.
3. $\mathbb{Z}$ üzerinde $x \mapsto 6x$ dönüşümünün yerelleştirmesinin örten olmadığı asalları bularak bu dönüşümün örten olmadığını gösterin.
:::
