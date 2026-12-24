---
title: Özet
source: content/G9-differential-topology/03-intersection-mod-2/summary.md
source_hash: "4345dd5c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $X$ kompakt ve $Z \subseteq N$ kapalı bir alt küme olsun, ayrıca $\dim X + \dim Z = \dim N$ olsun. $\# g^{-1}(Z)$ sayısının paritesi, $f$'ye homotop bütün transversal $g$'ler için aynıdır. Bu, $I_2(f, Z)$ sayısıdır (@def:mint-intersection-number, @thm:mint-homotopy).
- $W$ kompakt olmak üzere $X = \partial W$ ise ve $f$, $W$'ye genişliyorsa $I_2(f, Z) = 0$ olur (@thm:mint-boundary). $\dim X \geq 1$ ise ve $f$ sabit bir dönüşüme homotopsa bu sayı yine $0$'dır (@lem:mint-constant).
- Simit üzerinde $(a, b)$ ve $(c, d)$ sınıflarındaki ilmeklerin kesişim sayısı, bütün tam sayılar için, $2$ modülüne göre $ad - bc$'dir (@prop:mint-torus-loops).
- Bir $Z = \{y\}$ noktası için bu sayı $\deg_2 f$'dir. Özdeşlik dönüşümünün derecesi $1$'dir, bu yüzden pozitif boyutlu, sınırı olmayan kompakt bir manifold büzülebilir değildir (@prop:mint-degree, @prop:mint-contractible).
- $S \cdot S$ sayısı, normal demetin bir kesitinin sıfırlarını sayar. Bir yüzeydeki kapalı bir eğri ancak ve ancak $C \cdot C = 1$ ise tek yanlıdır (@lem:mint-sections, @prop:mint-one-sided).
- $\mathbb{R}P^n$ içinde tümleyen boyutlu doğrusal alt uzayların kesişim sayısı $1$'dir ve ortak sıfırları yozlaşmamış olan $n$ polinomun ortak sıfırlarının sayısı $2$ modülüne göre $d_1 \cdots d_n$'dir (@prop:mint-projective, @prop:mint-bezout).
- $W_2(f, \mathbf{y})$, $\mathbf{y}$'den hemen her yönde çıkan bir ışınla kesişmelerin sayısının paritesidir (@prop:mint-winding).
- Basit bağlantılı bir manifoldun kapalı bir alt kümesi olan bağlantılı bir hiperyüzey, manifoldu tam olarak iki parçaya ayırır ve yönlendirilebilirdir (@thm:mint-separation).
- Tek fonksiyon olan bir $S^n \to S^n$ dönüşümü için $\deg_2 f = 1$ olur. Bu yüzden $S^n$ üzerindeki $n$ tek fonksiyonun ortak bir sıfırı vardır ve bir hiperdüzlem $\mathbb{R}^n$ içindeki $n$ sınırlı kümeyi yarıya böler (@thm:mint-odd-map, @cor:mint-common-zero, @cor:mint-ham-sandwich).
- $(1, \varepsilon, \varepsilon^2)$ kadar bir itme, ışın testini tam sayı koordinatlar için kesin kılar (@alg:mint-ray-parity).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I_2(f, Z)$ | bir $f$ dönüşümünün bir $Z$ altmanifoldu ile mod 2 kesişim sayısı | @sec:mint-number |
| $S \cdot Z$ | kompakt bir $S$ altmanifoldunun içerme dönüşümü için aynı sayı | @sec:mint-number |
| $\deg_2 f$ | sürekli bir dönüşümün mod 2 derecesi | @sec:mint-degree |
| $W_2(f, \mathbf{y})$ | $f$'nin bir nokta etrafındaki mod 2 dolanım sayısı | @sec:mint-separation |
