# Реализация [идеи с уточнением поворотов](https://github.com/MathPerv/SVD-project/wiki/%D0%9D%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8%D1%81%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-SVD#%D0%B8%D0%B4%D0%B5%D1%8F-1-%D1%83%D1%82%D0%BE%D1%87%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE%D0%B2%D0%BE%D1%80%D0%BE%D1%82%D0%BE%D0%B2-%D0%B3%D0%B8%D0%B2%D0%B5%D0%BD%D1%81%D0%B0-%D0%B2-implicit-zero-shift--qr): 

Класс QR_zero_shift включает в себя реализацию алгоритма Implicit zero-shift QR и соответсвенное решение задачи оптимизации представленное [здесь ](https://github.com/MathPerv/SVD-project/wiki/%D0%9D%D0%B0%D0%BF%D1%80%D0%B0%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D1%8F-%D0%B8%D1%81%D1%81%D0%BB%D0%B5%D0%B4%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D1%8F-SVD#%D0%B8%D0%B4%D0%B5%D1%8F-1-%D1%83%D1%82%D0%BE%D1%87%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE%D0%B2%D0%BE%D1%80%D0%BE%D1%82%D0%BE%D0%B2-%D0%B3%D0%B8%D0%B2%D0%B5%D0%BD%D1%81%D0%B0-%D0%B2-implicit-zero-shift--qr). 
## Implicit zero-shift QR
По сути реализовано также, как в [LAWN #3, раздел 3](https://www.netlib.org/lapack/lawnspdf/lawn03.pdf). Стоит отметить, что данный алгоритм возвращает сингулярные числа с точностью до знака. В реализации кода можно поменять значения сингулярных чисел на положительные, перебрасывая знак на соответствующий вектор матрицы U:

$$
U*\Sigma*V^T = 
$$

$$
\begin{bmatrix}
u_1 \vert & \dots\vert & u_i & \dots\vert & u_n \\
\end{bmatrix}
\begin{bmatrix}
\sigma_1 &         & & &\\
         & \ddots  & & &\\
         &         & -\sigma_i & &\\
         &         & & \ddots &\\
         &         & & &\sigma_n \\
\end{bmatrix}
\begin{bmatrix}
v_1 \vert & \dots\vert & v_i & \dots\vert & v_n \\
\end{bmatrix}^T = 
$$

$$
\begin{bmatrix}
u_1 \vert & \dots\vert & -u_i & \dots\vert & u_n \\
\end{bmatrix}
\begin{bmatrix}
\sigma_1 &         & & &\\
         & \ddots  & & &\\
         &         & \sigma_i & &\\
         &         & & \ddots &\\
         &         & & &\sigma_n \\
\end{bmatrix}
\begin{bmatrix}
v_1 \vert & \dots\vert & v_i & \dots\vert & v_n \\
\end{bmatrix}^T
$$

Но данное действие ломает ортогональность, и, следовательно, данное разложение перестаёт быть сингулярным, так что рекомендуется пользоваться "странными" отрицательными значениями.
### Работа кода



## Уточнение поворотов (решение оптимизационный задачи)