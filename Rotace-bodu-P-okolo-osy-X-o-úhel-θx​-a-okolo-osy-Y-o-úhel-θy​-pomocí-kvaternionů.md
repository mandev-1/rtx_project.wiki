## Kvaterniony..

Pokud chceš rotovat bod \( P \) okolo osy \( X \) o úhel \(\theta_x\) a okolo osy \( Y \) o úhel \(\theta_y\) pomocí kvaternionů, postupuj podle následujících kroků:

### 1. Vytvoření kvaternionů pro jednotlivé rotace

#### Rotace okolo osy \( X \):
Pro rotaci okolo osy \( X \) o úhel \(\theta_x\):
\[ q_x = \cos\left(\frac{\theta_x}{2}\right) + \sin\left(\frac{\theta_x}{2}\right) \cdot i \]
\[ q_x = \left( \cos\left(\frac{\theta_x}{2}\right), \sin\left(\frac{\theta_x}{2}\right), 0, 0 \right) \]

#### Rotace okolo osy \( Y \):
Pro rotaci okolo osy \( Y \) o úhel \(\theta_y\):
\[ q_y = \cos\left(\frac{\theta_y}{2}\right) + \sin\left(\frac{\theta_y}{2}\right) \cdot j \]
\[ q_y = \left( \cos\left(\frac{\theta_y}{2}\right), 0, \sin\left(\frac{\theta_y}{2}\right), 0 \right) \]

### 2. Složený kvaternion pro kombinovanou rotaci
Abychom kombinovali rotaci okolo osy \( X \) a \( Y \), musíme vynásobit příslušné kvaterniony:
\[ q = q_y \cdot q_x \]

### 3. Inverzní kvaternion
Inverzní kvaternion \( q \):
\[ q^{-1} = \left( w, -x, -y, -z \right) \]

### 4. Rotace bodu \( P \)
Předpokládejme, že bod \( P = (p_x, p_y, p_z) \). Převod na kvaternion \( p \) bez reálné části:
\[ p = (0, p_x, p_y, p_z) \]

Rotace bodu \( P \) pomocí kvaternionové rotace:
\[ p' = q \cdot p \cdot q^{-1} \]

### Příklad
Předpokládejme, že chceme rotovat bod \( P = (1, 2, 3) \) okolo osy \( X \) o 45 stupňů (\(\pi/4\) rad) a okolo osy \( Y \) o 30 stupňů (\(\pi/6\) rad).

1. **Kvaternion pro rotaci okolo osy \( X \):**
\[ \theta_x = \frac{\pi}{4} \]
\[ q_x = \left( \cos\left(\frac{\pi}{8}\right), \sin\left(\frac{\pi}{8}\right), 0, 0 \right) \]

2. **Kvaternion pro rotaci okolo osy \( Y \):**
\[ \theta_y = \frac{\pi}{6} \]
\[ q_y = \left( \cos\left(\frac{\pi}{12}\right), 0, \sin\left(\frac{\pi}{12}\right), 0 \right) \]

3. **Kombinovaný kvaternion:**
\[ q = q_y \cdot q_x \]

4. **Inverzní kvaternion:**
\[ q^{-1} = \left( w, -x, -y, -z \right) \]

5. **Kvaternion bodu \( P \):**
\[ p = (0, 1, 2, 3) \]

6. **Rotace bodu:**
\[ p' = q \cdot p \cdot q^{-1} \]

Po výpočtech by se získal nový bod \( P' \).

### Shrnutí
1. Vytvoř kvaterniony pro jednotlivé rotace.
2. Kombinuj tyto kvaterniony násobením.
3. Vytvoř inverzní kvaternion pro rotaci zpět.
4. Převeď bod na kvaternion a aplikuj rotaci pomocí kombinovaného kvaternionu a jeho inverzního kvaternionu.

---

### Implementace v jazyce C

```c
#include <stdio.h>
#include <math.h>

typedef struct {
    float x, y, z;
} t_vec;

typedef struct {
    float w, x, y, z;
} t_quaternion;

t_vec normalize(t_vec v) {
    float length = sqrt(v.x * v.x + v.y * v.y + v.z * v.z);
    t_vec result = { v.x / length, v.y / length, v.z / length };
    return result;
}

t_quaternion create_quaternion(float angle, t_vec axis) {
    t_vec norm_axis = normalize(axis);
    float sin_half_angle = sin(angle / 2.0f);
    t_quaternion q = { cos(angle / 2.0f), norm_axis.x * sin_half_angle, norm_axis.y * sin_half_angle, norm_axis.z * sin_half_angle };
    return q;
}

t_quaternion multiply_quaternions(t_quaternion q1, t_quaternion q2) {
    t_quaternion result;
    result.w = q1.w * q2.w - q1.x * q2.x - q1.y * q2.y - q1.z * q2.z;
    result.x = q1.w * q2.x + q1.x * q2.w + q1.y * q2.z - q1.z * q2.y;
    result.y = q1.w * q2.y - q1.x * q2.z + q1.y * q2.w + q1.z * q2.x;
    result.z = q1.w * q2.z + q1.x * q2.y - q1.y * q2.x + q1.z * q2.w;
    return result;
}

t_quaternion inverse_quaternion(t_quaternion q) {
    t_quaternion result = { q.w, -q.x, -q.y, -q.z };
    return result;
}

t_vec rotate_point(t_vec p, t_quaternion q) {
    t_quaternion p_quat = { 0, p.x, p.y, p.z };
    t_quaternion q_inv = inverse_quaternion(q);
    t_quaternion q_p = multiply_quaternions(q, p_quat);
    t_quaternion q_p_q_inv = multiply_quaternions(q_p, q_inv);
    
    t_vec result = { q_p_q_inv.x, q_p_q_inv.y, q_p_q_inv.z };
    return result;
}

int main() {
    t_vec p = { 1, 2, 3 };

    float theta_x = M_PI / 4; // 45 degrees in radians
    float theta_y = M_PI / 6; // 30 degrees in radians

    t_vec axis_x = { 1, 0, 0 };
    t_vec axis_y = { 0, 1, 0 };

    t_quaternion q_x = create_quaternion(theta_x, axis_x);
    t_quaternion q_y = create_quaternion(theta_y, axis_y);
    t_quaternion q_combined = multiply_quaternions(q_y, q_x);

    t_vec p_rotated = rotate_point(p, q_combined);

    printf("Rotated point: (%f, %f, %f)\n", p_rotated.x, p_rotated.y, p_rotated.z);

    return 0;
}
```

Tento kód provede rotaci bodu \( (1, 2, 3) \) o 45 stupňů kolem osy \( X \) a o 30 stupňů kolem osy \( Y \). Výsledkem bude nový bod, který je rotován podle specifikovaných úhlů.