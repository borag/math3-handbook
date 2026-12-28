---
title: Evrenin ultrakuvveti
source: content/F9-forcing/10-measurable-cardinals/04-msbl-ultrapower.md
source_hash: "f61c1fb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

F2'de bir $\mathfrak{B}$ yapısının ultrakuvveti, bir indis kümesinden $B$'ye giden fonksiyonların sınıflarından oluşur. Şimdi $\mathfrak{B}$ olarak, $\in$ bağıntısıyla birlikte $\mathbf{V}$ evrenini alıyoruz. Bu bir küme değildir, bu yüzden üç yerde dikkatli olmamız gerekir. Fonksiyonların sınıfları fazla büyüktür, $\mathbf{V}$ içinde doğruluk tek bir formül değildir ve sonuç bir küme değil, bir sınıftır.

$S$ bir küme ve $U$, $S$ üzerinde bir ultrafiltre olsun. Bu kısımda bir *fonksiyon* $f, g, \dots$ her zaman tanım kümesi $S$ olan ve değerleri herhangi kümeler olan bir fonksiyondur.

## Sınıflar

$f$ ve $g$ fonksiyonları için şöyle tanımlayalım:
$$ f =_U g \iff \{s \in S : f(s) = g(s)\} \in U, \qquad f \in_U g \iff \{s \in S : f(s) \in g(s)\} \in U . $$ {#eq:msbl-ult-relations}
F2'deki gibi, $=_U$ bağıntısı bir denklik bağıntısıdır ve $\in_U$ onunla uyumludur. Ama $U$, $S$ olmayan bir küme içeriyorsa, $g =_U f$ olan $g$ fonksiyonları bir öz sınıf oluşturur: bu kümenin dışında $g$ herhangi değerler alabilir. Bir öz sınıf hiçbir şeyin elemanı olamaz. Dana Scott'ın bir hilesini kullanırız ve yalnızca olabilecek en küçük ranklı fonksiyonları tutarız (@def:cum-rank).

::: definition def:msbl-ultrapower (Evrenin ultrakuvveti)
Bir $f$ fonksiyonu için $[f]$, $g =_U f$ olan ve $g' =_U f$ olan hiçbir $g'$ fonksiyonunun rankı kendisininkinden küçük olmayan bütün $g$ fonksiyonlarının kümesi olsun. $U$ ile alınan **evrenin ultrakuvveti** (ultrapower of the universe) şu sınıftır:
$$ \operatorname{Ult}(\mathbf{V}, U) = \{[f] : f \text{, tanım kümesi şu olan bir fonksiyondur: } S\} $$
Bu sınıf şu $E$ bağıntısıyla birlikte alınır: $[f] \mathrel{E} [g]$ ancak ve ancak $f \in_U g$ ise doğrudur.
:::

$[f]$ kümesi boş değildir ve bir kümedir, çünkü bir $V_\alpha$ tarafından içerilir. $[f] = [g]$ ancak ve ancak $f =_U g$ ise doğrudur. Demek ki $\operatorname{Ult}(\mathbf{V}, U)$, $U$ parametreli bir formülle tanımlanan bir sınıftır ve $E$ de öyledir. @fig:msbl-ultrapower aynı sınıfa sahip iki fonksiyonu gösteriyor.

::: figure fig:msbl-ultrapower {fig=f9-msbl-ultrapower width=0.8}
$S$ üzerinde, büyük bir kümede aynı değerleri alan iki fonksiyon $f$ ve $g$. $S$'nin, bu fonksiyonların farklı olduğu parçasının ölçüsü $0$'dır. Bu yüzden ultrakuvvetin aynı elemanıdırlar: $[f] = [g]$.
:::

## Formül formül Łoś teoremi

F2'de Łoś teoremi (@thm:lsk-los) bütün formüller hakkında tek bir önermedir. Burada öyle olamaz: Tarski teoremi (@thm:inc-tarski) gereğince “$\varphi$, $\mathbf{V}$ içinde doğrudur”, $\varphi$ değişkenli bir formül değildir. Bu yüzden bir şema elde ederiz: her formül için bir teorem. Bir $\varphi$ formülü için $\varphi^{\operatorname{Ult}}$, $\in$ yerine $E$ konduğunda ve bütün niceleyiciler $\operatorname{Ult}(\mathbf{V}, U)$ üzerinde gezdiğinde elde ettiğimiz formül olsun.

::: theorem thm:msbl-los (Evren için Łoś teoremi)
$\varphi(x_1, \dots, x_n)$ kümeler teorisinin bir formülü olsun. ZFC şunu ispatlar: bir $S$ kümesi üzerindeki her $U$ ultrafiltresi ve tanım kümesi $S$ olan bütün $f_1, \dots, f_n$ fonksiyonları için,
$$ \varphi^{\operatorname{Ult}}([f_1], \dots, [f_n]) \iff \{s \in S : \varphi(f_1(s), \dots, f_n(s))\} \in U . $$ {#eq:msbl-los}
:::

::: proof
$\varphi$ üzerinde tümevarım kullanırız. Tümevarım ZFC'nin dışında yapılır: $\varphi$'nin parçaları için olan ispatlardan $\varphi$ için bir ispat kurarız. @eq:msbl-los eşdeğerliğinin sağ tarafındaki küme için $\| \varphi \|$ yazarız.

$x_1 = x_2$ ve $x_1 \in x_2$ için iddia, tanımın kendisidir. $\neg \varphi$ ve $\varphi \wedge \psi$ için iddia, ultrafiltreler hakkındaki iki olgudan çıkar: $S \setminus A \in U$ ancak ve ancak $A \notin U$ ise doğrudur ve $A \cap B \in U$ ancak ve ancak $A \in U$ ve $B \in U$ ise doğrudur.

$\varphi$, $\exists y\, \psi(y, x_1, \dots, x_n)$ olsun. $\varphi^{\operatorname{Ult}}$, $[f_1], \dots, [f_n]$ için doğruysa, öyle bir $g$ fonksiyonu vardır ki $\psi^{\operatorname{Ult}}$, $[g], [f_1], \dots, [f_n]$ için doğrudur. $\psi$ için olan iddia gereğince $\| \psi(g, f_1, \dots, f_n) \|$ kümesi $U$'nun elemanıdır. Bu küme $\| \varphi(f_1, \dots, f_n) \|$ kümesinin bir alt kümesidir, bu yüzden o küme de $U$'nun elemanıdır.

Tersine, $A = \| \varphi(f_1, \dots, f_n) \| \in U$ olsun. Her $s \in A$ için $\psi(y, f_1(s), \dots, f_n(s))$ sağlanacak şekilde bir $y$ vardır. Olabilecek $y$'ler bir öz sınıf oluşturabilir. Bu yüzden bunlardan en küçük ranklı olanların kümesini alırız ve seçim aksiyomu ile her $s \in A$ için bu kümenin bir $g(s)$ elemanını seçeriz. $s \notin A$ için $g(s) = \emptyset$ olsun. O zaman $A \subseteq \| \psi(g, f_1, \dots, f_n) \|$ olur. Demek ki bu küme $U$'nun elemanıdır ve $\psi$ için olan iddia gereğince $\varphi^{\operatorname{Ult}}$ formülü $[f_1], \dots, [f_n]$ için doğrudur.
:::

Bir $x$ kümesi için $c_x$, $S$ üzerinde değeri $x$ olan sabit fonksiyon olsun. @eq:msbl-los içine sabit fonksiyonlar koyarsak, sağ taraftaki küme $S$ ya da $\emptyset$ olur. Böylece her $\varphi$ için şunu elde ederiz:
$$ \varphi^{\operatorname{Ult}}([c_{x_1}], \dots, [c_{x_n}]) \iff \varphi(x_1, \dots, x_n) . $$ {#eq:msbl-constants}
Özel olarak, ZFC'nin her aksiyomu $\operatorname{Ult}(\mathbf{V}, U)$ içinde doğrudur. Bu her ultrafiltre için, $\omega$ üzerindeki bir ultrafiltre için de böyledir.

## Ultrakuvvet ne zaman iyi temellidir

$\operatorname{Ult}(\mathbf{V}, U)$ sınıfını $\mathbf{V}$ ile karşılaştırmak istiyoruz ve bunun için geçişken bir sınıf istiyoruz. Bağıntısı olan bir sınıfın, bağıntı iyi temelli, küme benzeri ve genişlemeli ise geçişken bir çöküşü vardır.

::: theorem thm:msbl-ultrapower-wf (İyi temelli ultrakuvvetler)
$U$, bir $S$ kümesi üzerinde bir ultrafiltre olsun. $\operatorname{Ult}(\mathbf{V}, U)$ sınıfının $E$ bağıntısı ancak ve ancak $U$ sayılabilir tam ise iyi temellidir. Bu durumda tek bir geçişken $M$ sınıfı ve $(\operatorname{Ult}(\mathbf{V}, U), E)$ yapısından $(M, \in)$ yapısına tek bir $\pi$ izomorfizması vardır.
:::

::: proof
İspatın üç parçası vardır. $U$ sayılabilir tam ise, $E$ için sonsuz azalan bir dizi, bir $s$ noktasında kümelerin azalan bir dizisini verirdi. $U$ sayılabilir tam değilse, azalan bir dizi yazarız. İyi durumda $E$ üzerinde özyineleme çöküşü verir.

*Sayılabilir tam ultrafiltreler.* $U$ sayılabilir tam olsun ve ultrakuvvetin elemanlarından oluşan boş olmayan bir kümenin $E$ için minimal elemanı olmadığını varsayalım. O zaman her $n$ için $[f_{n + 1}] \mathrel{E} [f_n]$ olacak şekilde $f_0, f_1, \dots$ fonksiyonlarını seçebiliriz. $B_n = \{s : f_{n + 1}(s) \in f_n(s)\}$ kümeleri $U$'nun elemanıdır ve $\bigcap_n B_n$ de öyledir. Bu kesişimde bir $s$ alın. O zaman $f_0(s) \ni f_1(s) \ni f_2(s) \ni \dots$ olur ve bu, temel aksiyomuna aykırıdır.

*Diğer ultrafiltreler.* $n \in \omega$ için $A_n \in U$ ve $\bigcap_n A_n \notin U$ olsun. $A_n$ yerine $A_0 \cap \dots \cap A_n$ koyabilir, sonra her kümeden $\bigcap_n A_n$ kesişimini çıkarabiliriz, çünkü bu kesişimin tümleyeni $U$'nun elemanıdır. Bu yüzden $A_0 \supseteq A_1 \supseteq \dots$ ve $\bigcap_n A_n = \emptyset$ olduğunu varsayabiliriz. $s \in S$ için $r(s)$, $s \in A_n$ olan $n$'lerin sayısı olsun; bu sayı sonludur. Ayrıca $f_n(s) = \max(r(s) - n, 0)$ olsun. $s \in A_n$ için $r(s) \ge n + 1$ olur, dolayısıyla $f_{n + 1}(s) \in f_n(s)$ olur. Demek ki her $n$ için $[f_{n + 1}] \mathrel{E} [f_n]$ olur ve $E$ iyi temelli değildir.

*Çöküş.* $U$ sayılabilir tam olsun. $E$ bağıntısı *genişlemeli*dir, çünkü @thm:msbl-los gereğince genişleme aksiyomu ultrakuvvette doğrudur. Bağıntı *küme benzeri*dir: $[g] \mathrel{E} [f]$ ise, $g$'yi ölçüsü $0$ olan bir küme üzerinde değiştirip bütün $s$ için $g(s) \in f(s) \cup \{\emptyset\}$ elde edebiliriz. Bu türden fonksiyonlar bir küme oluşturur, bu yüzden $[g] \mathrel{E} [f]$ olan $[g]$'ler bir küme oluşturur.

@thm:absm-recursion gereğince $\operatorname{Ult}(\mathbf{V}, U)$ üzerinde şunu sağlayan tek bir $\pi$ sınıf fonksiyonu vardır:
$$ \pi(x) = \{\pi(y) : y \mathrel{E} x\} . $$ {#eq:msbl-collapse}
$M$, bu fonksiyonun değerlerinin sınıfı olsun. O zaman $M$ geçişkendir ve $y \mathrel{E} x$ ise $\pi(y) \in \pi(x)$ olur. Gerisi, kümeler için Mostowski teoremindeki gibidir (@thm:tfr-mostowski). Birincisi, $\pi$ birebirdir. Değilse, en az bir $x' \ne x$ için $\pi(x) = \pi(x')$ olan $x$'ler arasından $E$ için minimal olan bir $x$ alın. Böyle bir eleman vardır, çünkü $E$ iyi temelli ve küme benzeridir. $y \mathrel{E} x$ için $\pi(y) = \pi(y')$ olan bir $y' \mathrel{E} x'$ vardır ve $x$'in seçiminden dolayı $y = y'$ olur. $y' \mathrel{E} x'$ için $\pi(y) = \pi(y')$ olan bir $y \mathrel{E} x$ vardır ve yine $y = y'$ olur. Demek ki $x$ ve $x'$, $E$ için aynı elemanlara sahiptir ve $x = x'$ olur. İkincisi, $\pi(y) \in \pi(x)$ ise, en az bir $z \mathrel{E} x$ için $\pi(y) = \pi(z)$ olur. Dolayısıyla $y = z$ ve $y \mathrel{E} x$ olur. Geçişken bir sınıfa giden bir izomorfizma @eq:msbl-collapse eşitliğini sağlamak zorundadır, bu yüzden $\pi$ ve $M$ biriciktir.
:::

Bu ispattaki “sınıf” sözcüğü her zaman, tanımı olan bir sınıf anlamına gelir. Burada $M$ ve $\pi$'nin tanımı yalnızca $U$ parametresini kullanır. “Bütün geçişken sınıflar” hakkındaki teorem yine bir şemadır.

@eq:msbl-descending içindeki fonksiyonların bir rastlantı olmadığını görüyoruz. Kısım 10.1'deki tablo, $S = \omega$ ve $A_n = \{k : k > n\}$ için ikinci parçanın ispatıdır.

## Gömme

Bundan sonra $U$ sayılabilir tam olsun. $\operatorname{Ult}(\mathbf{V}, U)$ sınıfını unutur ve onun çöküşü olan $M$ ile çalışırız. $M$'nin $\pi([f])$ elemanı için $[f]$ yazarız. Demek ki $M$'nin her elemanı, $S$ üzerindeki bir $f$ fonksiyonu için $[f]$ biçimindedir ve şunlar geçerlidir:
$$ [f] \in [g] \iff \{s : f(s) \in g(s)\} \in U, \qquad [f] = [g] \iff \{s : f(s) = g(s)\} \in U . $$ {#eq:msbl-brackets}
Bir $x$ kümesi için $j(x) = [c_x]$ olsun. Bu, bir $j : \mathbf{V} \to M$ sınıf fonksiyonu tanımlar.

$\pi$ bir izomorfizma olduğundan @thm:msbl-los, $M$ için doğrudur: her $\varphi$ formülü için $\varphi^M([f_1], \dots, [f_n])$ görelileştirmesi ancak ve ancak $\{s : \varphi(f_1(s), \dots, f_n(s))\} \in U$ ise doğrudur. Sabit fonksiyonlarla şunu elde ederiz:
$$ \varphi(x_1, \dots, x_n) \iff \varphi^M(j(x_1), \dots, j(x_n)) . $$ {#eq:msbl-elementary}

$M$ nedir? Geçişken bir sınıftır ve ZFC'nin her aksiyomu onun içinde doğrudur. Bütün ordinalleri içerir. $\alpha$ bir ordinal ise $j(\alpha)$, $M$'nin bir ordinalidir ve $j$ ordinaller üzerinde artandır. Bu yüzden $j(\alpha) \ge \alpha$ olur, çünkü ordinaller üzerinde artan bir dönüşüm hiçbir zaman argümanının altına inmez. Dolayısıyla $\alpha \in M$ olur, çünkü $M$ geçişkendir. Demek ki $M$, içinde seçim aksiyomunun doğru olduğu bir [[inner-model]] olur.

$U$ temel bir ultrafiltre ise yeni bir şey çıkmaz: $M = \mathbf{V}$ olur ve $j$ birim fonksiyondur (@exr:msbl-principal-ult). Sonraki kısımda, ölçülebilir bir kardinal üzerinde temel olmayan bir $U$'ya bakacağız. O zaman $M$, $\mathbf{V}$ değildir ve $j$ bir ordinali yerinden oynatır.

::: check chk:msbl-ultrapower
1. $U$, $S$ üzerinde bir ultrafiltre olsun. Ultrakuvvetin hangi elemanı boş kümenin tanımını sağlar? Bu elemanın $=_U$ için sınıfındaki bütün fonksiyonları betimleyin.
2. İki $a$ ve $b$ fonksiyonu için $f(s) = \{a(s), b(s)\}$ olsun. $M$ içinde $[f] = \{[a], [b]\}$ olduğunu gösterin.
3. @thm:msbl-los ispatı, $U$'nun yalnızca bir filtre değil, bir ultrafiltre olduğunu nerede kullanır?
4. $U$, $\omega$ üzerinde temel olmayan bir ultrafiltre olsun. “Ordinallerin sonsuz azalan bir dizisi yoktur” cümlesi $\operatorname{Ult}(\mathbf{V}, U)$ içinde doğrudur. Bu neden @eq:msbl-descending ile çelişmez?
:::
