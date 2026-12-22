---
title: Boole cebirleri
source: content/F2-logic/02-boolean-algebras-sat/03-bool-algebras.md
source_hash: "bfa40e3c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1 içindeki mantık yasaları ile F1 içindeki küme yasaları, farklı sembollerle yazılmış aynı listedir: $\cap$ yerine $\wedge$, $\cup$ yerine $\vee$, tümleyen yerine $\neg$. G. Boole 1854'te mantığı sınıflar üzerine kurulu bir cebir olarak ele aldı [@boole1854] ve iki listenin ortak yapısına bugün Boole cebiri denir. Bu kısım aksiyomları, dört örneği ve onlardan çıkan yasaları verir.

## Aksiyomlar

::: definition def:bool-algebra (Boole cebiri)
$\vee$ (birleşim), $\wedge$ (kesişim) ve $a \mapsto a'$ (tümleyen) işlemleri ve $0 \neq 1$ olan iki elemanı bulunan ve bütün $a, b, c \in B$ için şunları sağlayan bir $B$ kümesine **Boole cebiri** (Boolean algebra) denir:

1. $a \vee b = b \vee a$ ve $a \wedge b = b \wedge a$;
2. $a \vee (b \wedge c) = (a \vee b) \wedge (a \vee c)$ ve $a \wedge (b \vee c) = (a \wedge b) \vee (a \wedge c)$;
3. $a \vee 0 = a$ ve $a \wedge 1 = a$;
4. $a \vee a' = 1$ ve $a \wedge a' = 0$.
:::

::: lean def:bool-algebra
:::

Bunlar, E. V. Huntington'ın 1904'te verdiği postulatlara yakındır [@huntington1904]. Birleşme özelliği aralarında yoktur, çünkü diğerlerinden çıkar (@exr:bool-huntington). Her aksiyom bir çift olarak gelir ve her çiftin ikinci yarısı, birinci yarıda $\vee$ ile $\wedge$ sembollerinin ve $0$ ile $1$ sembollerinin yerleri değiştirilerek elde edilir. Bu yüzden aynı yer değiştirme, aksiyomlardan çıkan her yasayı, ispatında da aynı yer değiştirme yapılarak, başka bir yasaya dönüştürür. Bu, dualite ilkesidir.

## Örnekler

1. Boş olmayan bir $X$ kümesinin kuvvet kümesi $\mathcal{P}(X)$. İşlemler $\cup$, $\cap$ ve $A' = X \setminus A$ tümleyenidir, $0 = \varnothing$ ve $1 = X$ alınır. Aksiyomlar F1 içindeki küme yasalarıdır.
2. $a \vee b = \max(a, b)$, $a \wedge b = \min(a, b)$ ve $a' = 1 - a$ ile $\mathbf{2} = \{0, 1\}$ kümesi. Bu, bir elemanlı $X$ kümesi için $\mathcal{P}(X)$ ile aynıdır; $\varnothing$'yi 0'a ve $X$'i 1'e gönderen birebir örten eşleme bunu gösterir.
3. $A$ ya da $\mathbb{N} \setminus A$ sonlu olan $A \subseteq \mathbb{N}$ alt kümeleri, işlemler $\mathcal{P}(\mathbb{N})$ içindeki gibi. Bu tür kümelerin birleşimi, kesişimi ve tümleyeni yine bu türdendir (@exr:bool-finite-cofinite).
4. Denklik sınıflarına ayrılmış formüller; bu örneği şimdi kuruyoruz.

$V$ bir değişkenler kümesi ve $F_V$, değişkenleri $V$ içinde olan formüllerin kümesi olsun. Mantıksal denklik, $F_V$ üzerinde bir denklik bağıntısıdır. $\varphi$'nin sınıfını $[\varphi]$ ile ve bölüm kümesini (@def:quotient-set) $\mathcal{L}_V$ ile gösterelim.

::: proposition prop:bool-lindenbaum (Lindenbaum cebiri)
$[\varphi] \vee [\psi] = [\varphi \vee \psi]$, $[\varphi] \wedge [\psi] = [\varphi \wedge \psi]$ ve $[\varphi]' = [\neg \varphi]$ işlemleri $\mathcal{L}_V$ üzerinde iyi tanımlıdır. $0 = [\bot]$ ve $1 = [\neg \bot]$ ile birlikte $\mathcal{L}_V$'yi bir Boole cebiri yaparlar.
:::

::: proof
$\varphi \equiv \varphi_1$ ve $\psi \equiv \psi_1$ ise $\varphi \vee \psi \equiv \varphi_1 \vee \psi_1$ olur, çünkü bir tikel evetlemenin değeri yalnızca parçalarının değerlerine bağlıdır. Aynısı $\wedge$ ve $\neg$ için de geçerlidir. Böylece sonucun sınıfı seçilen temsilcilere bağlı değildir. Her aksiyom formüllerin bir denkliğidir, örneğin $\varphi \wedge \neg \varphi \equiv \bot$, ve her biri doğruluk tablolarından çıkar. Son olarak $\bot \not\equiv \neg \bot$.
:::

::: lean prop:bool-lindenbaum
:::

Bu, $V$'nin **Lindenbaum cebiri**dir (Lindenbaum algebra). $V = \{p, q\}$ için 16 elemanı vardır; her biri iki argümanlı bir Boole fonksiyonuna karşılık gelir (@fig:bool-lindenbaum).

::: figure fig:bool-lindenbaum {fig=f2-bool-lindenbaum width=0.8}
$\mathcal{L}_{\{p, q\}}$ cebirinin 16 elemanı, her sınıf için bir formülle, tabloda değeri 1 olan satır sayısına göre beş düzeyde. $\varphi \models \psi$ ise ve $\psi$'nin tablosunda tam olarak bir tane fazla 1 varsa, bir çizgi $[\varphi]$'yi üstündeki $[\psi]$'ye bağlar. En alttaki $[\bot]$, en üstteki $[\neg \bot]$'dur.
:::

## Sıralama ve yasalar

::: proposition prop:bool-laws (Boole cebiri yasaları)
Her Boole cebirinde, bütün $a, b, c$ için:

1. $a \vee a = a$ ve $a \wedge a = a$;
2. $a \vee 1 = 1$ ve $a \wedge 0 = 0$;
3. $a \vee (a \wedge b) = a$ ve $a \wedge (a \vee b) = a$;
4. $a \vee b = 1$ ve $a \wedge b = 0$ ise $b = a'$; dolayısıyla $a'' = a$, $0' = 1$ ve $1' = 0$;
5. $(a \vee b) \vee c = a \vee (b \vee c)$ ve $(a \wedge b) \wedge c = a \wedge (b \wedge c)$;
6. $(a \vee b)' = a' \wedge b'$ ve $(a \wedge b)' = a' \vee b'$.
:::

::: proof
Dualiteyle her maddenin ilk yarısını ispatlarız. (1) $a = a \vee 0 = a \vee (a \wedge a') = (a \vee a) \wedge (a \vee a') = (a \vee a) \wedge 1 = a \vee a$. (2) $a \vee 1 = (a \vee 1) \wedge (a \vee a') = a \vee (1 \wedge a') = a \vee a' = 1$. (3) (2) sayesinde $a \vee (a \wedge b) = (a \wedge 1) \vee (a \wedge b) = a \wedge (1 \vee b) = a \wedge 1 = a$. (4) Şunu elde ederiz:
$$ b = b \wedge (a \vee a') = (b \wedge a) \vee (b \wedge a') = (a \wedge a') \vee (b \wedge a') = (a \vee b) \wedge a' = 1 \wedge a' = a'. $$
$a'$ ve $a$ elemanları $a' \vee a = 1$ ve $a' \wedge a = 0$ sağlar, bu yüzden $a = a''$. Ayrıca $0 \vee 1 = 1$ ve $0 \wedge 1 = 0$ olduğundan $1 = 0'$ olur. (5) @exr:bool-huntington alıştırmasıdır. (6) (4) sayesinde $(a \vee b) \vee (a' \wedge b') = 1$ ve $(a \vee b) \wedge (a' \wedge b') = 0$ göstermek yeter. (2), (5) ve dağılma özelliğiyle birincisi $(a \vee b \vee a') \wedge (a \vee b \vee b') = 1 \wedge 1$, ikincisi $(a \wedge a' \wedge b') \vee (b \wedge a' \wedge b') = 0 \vee 0$ olur.
:::

::: lean prop:bool-laws
:::

$a \wedge b = a$ olduğunda $a \leq b$ tanımlayalım. (3) sayesinde bu, ancak ve ancak $a \vee b = b$ ise geçerlidir. Bu bir kısmi sıralamadır: (1) sayesinde $a \leq a$, ve antisimetri ile geçişkenlik değişme özelliğinden ve (5)'ten çıkar. Bu sıralamada $a \vee b$, $a$ ile $b$'nin en küçük üst sınırı, $a \wedge b$ en büyük alt sınırı, $0$ en küçük eleman ve $1$ en büyük elemandır. $\mathcal{P}(X)$ içinde sıralama $\subseteq$'dir. $\mathcal{L}_V$ içinde ancak ve ancak $\varphi \models \psi$ ise $[\varphi] \leq [\psi]$ olur, çünkü ikisi de $\varphi \wedge \psi \equiv \varphi$ der. Yani Lindenbaum cebirinin sıralaması anlamsal sonuçtur.

## Boole halkaları

Bir Boole cebiri aynı zamanda her elemanın kendi karesine eşit olduğu bir halkadır. Toplam, kümelerin simetrik farkının ve F1'deki “özel veya” bağlacının ($\oplus$) karşılığıdır.

::: proposition prop:bool-ring (Boole cebirleri halkadır)
Bir $B$ Boole cebirinde $a \oplus b = (a \wedge b') \vee (a' \wedge b)$ ve $ab = a \wedge b$ olsun. O zaman $(B, \oplus, \cdot, 0, 1)$, her $a$ için $aa = a$ ve $a \oplus a = 0$ olan bir değişmeli halkadır. Tersine, her $a$ için $aa = a$ olan bir $R$ halkasında $0 \neq 1$ ise $a \vee b = a + b + ab$, $a \wedge b = ab$ ve $a' = 1 + a$ işlemleri $R$'yi bir Boole cebiri yapar.
:::

::: lean prop:bool-ring
:::

İspat, hesaplamalardan oluşan bir listedir (@exr:bool-ring). $\mathcal{P}(X)$ içinde toplam $(A \setminus C) \cup (C \setminus A)$ simetrik farkıdır, $\mathbf{2}$ içinde ise 2 modülünde toplamadır.

::: check chk:bool-algebras
1. $\mathcal{P}(\{1, 2, 3\})$ içinde $\{1, 2\} \wedge \{2, 3\}'$ ve $\{1\} \oplus \{1, 2\}$ değerlerini hesaplayın.
2. Her Boole cebirinde $a \wedge (a' \vee b) = a \wedge b$ olduğunu ispatlayın.
3. $\mathcal{L}_{\{p, q\}}$ içinde $[p \wedge q] \leq [p \vee q]$ midir? $[p] \leq [q]$ müdür?
:::
