
Let us give $Q = (x_q,y_q)$ the point rappresenting the center of polar map,

and $\alpha$ the direction angle of polar map from the point $Q$,

and $\Delta \alpha$ the direction range of polar map sectpr

and $A B C D$ a square centered in $P = (x_p, y_p)$ of size $l$.

 ```
 A-------B
 |       |
 |   P   |
 |       |
 D-------C
 ```

We have 

$\alpha_l = \alpha - \Delta \alpha$ the left limit direction

$\alpha_r = \alpha + \Delta \alpha$ the right limit direction

$x_l = x_p - l$ left abscissa of square

$x_r = x_p + l$ right abscissa of square

$y_r = y_p - l$ front ordinate of square

$y_f = y_p + l$ rear ordinate of square

$A = (x_l, y_f)$ the front left square corner

$B = (x_r, y_f)$ the front right square corner

$C = (x_r, y_r)$ the rear right square corner

$D = (x_l, y_r)$ the rear left square corner

Let us calculate if $S = (x_s,y_s) \in ABCD$ the point of the square closest to point $Q$ whose direction is in the range $\alpha \pm \Delta \alpha$ exists.

## Case 1 (Container Square)

The square contains the point $Q$, $(x_q \ge x_l \cap x_q \le x_r \cap y_q \ge y_r \cap y_q \le y_f)$.

The point $Q$ itself is the nearest point.

## Case 2 (Front Right Square)

The square is in front right of $Q$, $(x_q < x_l \cap y_q < x_r)$.

The absolute nearest point is $D$ and $A, C$ are the adjacent square points

The direction of the three points are

$\beta = \measuredangle \overline{QD}$

$\beta_l = \measuredangle \overline{Q A}$

$\beta_r = \measuredangle \overline{Q C}$

If $\alpha_r < \beta_l \cup \alpha_l > \beta_r$ then the square  is not in the direction range and the nearest point does not exits.

If $\alpha - \beta <= \Delta \alpha$ then the point $P_0$ is the nearest point.

If $\alpha_r < \beta$ then the nearest point lays in the square left edge $\overline{AD}$

$x_s = x_l$

$y_s = \frac{x_l - x_q}{\tan \alpha_r} + y_q |_{\alpha_r \le \frac{\pi}{2}}$

$y_s = (x_l - x_q) \tan (\frac{\pi}{2} - \alpha_r) + y_q |_{\alpha_r > \frac{\pi}{2}}$

Otherwise then the nearest point lays in the square rear edge $\overline{CD}$

$x_s = (y_r - y_q) \tan \alpha_l + x_q |_{\alpha_l \le \frac{\pi}{2}}$

$x_s = \frac{y_r - y_q} {\tan (\frac{\pi}{2} - \alpha_l)} + x_q |_{\alpha_l > \frac{\pi}{2}}$

$y_s = y_r$

### Computational Limit Tests

$\beta_l \rightarrow 0^+$

$y_q = \frac{y_r \tan \beta - y_f \tan \beta_l}{\tan \beta - \tan \beta_l}$

$x_q = x_l - (y_l - y_q) \tan \beta_l$

| $x_l$ | $y_r$ | $y_f$ | $x_q$ | $y_q$ | $\beta$ | $\beta_l$ | $\alpha$ | $\alpha_r$ | $x_s$ | $y_s$ |
|---|---|---|---|---|---|---|---|---|---|---|
| 0.5 | 0.5 | 1.5 | 4.738E-1 | 6.092E-4 | 3 | 1 | 1 | 2 | 0.5 | 7.509E-1 |

---

$\beta_l \rightarrow (\frac{\pi}{2})^-$

$y_q = \frac{y_r \tan(\frac{\pi}{2}-\beta_l) - y_f \tan((\frac{\pi}{2}-\beta)}{\tan(\frac{\pi}{2}-\beta_l) -\tan((\frac{\pi}{2}-\beta)}$

$x_q = x_l - \frac{y_l - y_q}{ \tan(\frac{\pi}{2}- \beta_l)}$

| $x_l$ | $y_r$ | $y_f$ | $x_q$ | $y_q$ | $\beta$ | $\beta_l$ | $\alpha$ | $\alpha_r$ | $x_s$ | $y_s$ |
|---|---|---|---|---|---|---|---|---|---|---|
| 0.5 | 0.5 | 1.5 | -28.11 | 6.092E-4 | 89 | 87 | 87 | 88 | 0.5 | 9.997E-1 |

---

$\beta_r \rightarrow 0^+ \implies x_q = x_l - (y_r - y_q) \tan \beta_r$

$\beta_r \rightarrow (\frac{\pi}{2})^- \implies y_q = y_r - (x_l - x_q) \tan (\frac{\pi}{2} - \beta_r)$
