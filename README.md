<div align="left">

### 42_cursus_printf![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

![C](https://img.shields.io/badge/c-%2300599C.svg?style=for-the-badge&logo=c&logoColor=white)

<nav>

### Summary![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)

<ul>
    <li><a href="#introduction">Introduction</a></li>
    <li><a href="#common-instructions">Common Instructions</a></li>
    <li><a href="#mandatory-part">Mandatory Part</a></li>
    <li><a href="#code-overview">Code Overview</a></li>
    <li><a href="#conclusion">Conclusion</a></li>
</ul>
</nav>

### Introduction![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="introduction">

<div align="justify">

The `printf` project involves recreating the `libc`'s `printf()` function. This will introduce you to variadic functions in C, a critical skill for handling functions that accept an indefinite number of arguments. Implementing this function will help you understand more about handling different data types and formatting output.

</div>
</section>

<div align="left">

### Common Instructions![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="common-instructions">

<ul>
    <li>The project must be written in C and conform to the coding norm.</li>
    <li>Functions must handle errors gracefully without causing unexpected termination (e.g., segmentation faults).</li>
    <li>All allocated memory must be properly freed to avoid leaks.</li>
    <li>A Makefile must be provided to compile the project with the necessary flags: -Wall, -Wextra, and -Werror.</li>
    <li>The Makefile should include at least the rules: <code>$(NAME)</code>, <code>all</code>, <code>clean</code>, <code>fclean</code>, and <code>re</code>.</li>
    <li>The library must be created with the <code>ar</code> command; <code>libtool</code> is forbidden.</li>
</ul>
</section>
</div>

<div align="left">

### Mandatory Part![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="mandatory-part">

<p>The function must have the prototype <code>int ft_printf(const char *, ...);</code>, return the number of characters printed like the original, and be delivered as a static library. The buffer management of the original <code>printf()</code> must not be implemented.</p>
<p>Your implementation of <code>ft_printf()</code> must handle the following conversions: <code>c</code>, <code>s</code>, <code>p</code>, <code>d</code>, <code>i</code>, <code>u</code>, <code>x</code>, <code>X</code>, and <code>%</code>.</p>
<ul>
    <li><code>%c</code> Prints a single character.</li>
    <li><code>%s</code> Prints a string.</li>
    <li><code>%p</code> Prints a <code>void *</code> pointer in hexadecimal format.</li>
    <li><code>%d</code> and <code>%i</code> Print a signed integer in base 10.</li>
    <li><code>%u</code> Prints an unsigned decimal (base 10) number.</li>
    <li><code>%x</code> Prints a number in hexadecimal (base 16) lowercase.</li>
    <li><code>%X</code> Prints a number in hexadecimal (base 16) uppercase.</li>
    <li><code>%%</code> Prints a percent sign.</li>
</ul>
</section>
</div>

<div align="left">

### Code Overview![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="code-overview">

<p>The project is organized into three source files in <code>Src/</code> and one header in <code>Includes/</code>:</p>
<ul>
    <li><code>ft_printf.c</code>: Contains <code>ft_printf()</code>, which walks through the format string, writes plain characters one by one and, when a <code>%</code> is followed by a known specifier, hands the next argument to the right printing function. It also contains <code>is_conversion()</code>, which checks the specifier against <code>cspdiuxX%</code>, and <code>print_conversion()</code>, which reads the argument with <code>va_arg</code> in the matching type. Every printing function returns the number of characters it wrote, and <code>ft_printf()</code> returns their sum.</li>
    <li><code>print_conversion.c</code>: Contains the number printing functions:
        <ul>
            <li><code>ft_print_digit_lower()</code> and <code>ft_print_digit_upper()</code>: recursive printing in a given base, used in base 16 for <code>%x</code> and <code>%X</code>.</li>
            <li><code>ft_putnbr()</code>: signed integers, with a special case for <code>INT_MIN</code>.</li>
            <li><code>ft_put_unsigned()</code>: unsigned integers.</li>
            <li><code>ft_putadd()</code>: pointers, printed as <code>0x</code> followed by the address in lowercase hexadecimal, or <code>(nil)</code> for a null pointer.</li>
        </ul>
    </li>
    <li><code>util.c</code>: Contains <code>ft_putchar()</code> and <code>ft_putstr()</code>, which prints <code>(null)</code> when given a null string.</li>
    <li><code>ft_printf.h</code>: Declares the prototypes and includes <code>stdarg.h</code> for the variadic macros.</li>
</ul>

<h3>Build</h3>
<p>The Makefile compiles the sources into <code>Obj/</code> and archives them with <code>ar</code> into the static library <code>ft_printf.a</code>:</p>

```bash
make
```
</section>
</div>

<div align="left">

### Conclusion![---------------------------------------------------](https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png)
<section id="conclusion">

<div align="justify">

ft_printf is a short project, but it is the first one built around a variadic function, with <code>va_start</code>, <code>va_arg</code> and <code>va_end</code>. The functions written here were later added to my <a href="https://github.com/FlorentBelotti/42_cursus_libft">libft</a> (<code>Custom/ft_printf_*.c</code>), so the following projects, such as FdF, use them for their output.

</div>
</section>
</div>

</div>
