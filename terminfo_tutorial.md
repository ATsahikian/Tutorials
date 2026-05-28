# The Complete History and Architecture of Terminfo
## A Deep Dive from Teletypes to Modern Terminal Emulators

---

## Chapter 1: The Problem — A Tower of Babel in Terminal Hardware

### 1.1 The Teletype Era (1960s–mid 1970s)

The story of terminfo begins not with software, but with hardware. In the earliest days of Unix — developed by Ken Thompson and Dennis Ritchie at AT&T Bell Labs starting in 1969 — the primary interface to a computer was the **teletype** (TTY), an electromechanical device that printed output on paper and accepted keyboard input. The teletype was conceptually simple: characters went in, characters came out, one line at a time. There was no screen, no cursor, and no notion of "moving" to a position on a display.

The Unix kernel's TTY subsystem was designed around this model. It consisted of two layers:

- **The TTY device driver**: handled physical hardware I/O, interrupt requests, baud rate, parity, and word length.
- **The line discipline**: provided local echo, line editing (backspace, kill-line), input/output mode processing, and character mapping.

This architecture was terminal-independent, but only because it dealt with the lowest common denominator — sequential character streams. There was nothing to abstract because there was nothing complex to abstract.

### 1.2 The CRT Revolution

By the mid-1970s, CRT (cathode-ray tube) video terminals began replacing teletypes. These devices — the ADM-3A from Lear Siegler, the Hazeltine 1500, the DEC VT52, and later the legendary DEC VT100 (introduced in 1978) — brought transformative capabilities: cursor positioning, screen clearing, character attributes (bold, underline, reverse video), and scrolling regions.

But there was a catch. **Every manufacturer used different escape sequences.** To clear the screen:

- The ADM-3A used `\032` (Ctrl-Z)
- The Hazeltine 1500 used `~\034`
- The VT100 used `\033[2J` (ESC [ 2 J)
- The HP 2645 used `\033H\033J`

To move the cursor to row 5, column 10:

- The ADM-3A used `\033=\045\052` (ESC = row+32 col+32)
- The VT100 used `\033[5;10H`
- The Televideo 950 used `\033=\045\052` (same as ADM-3A, by coincidence)

Programs that needed full-screen interaction — editors, file managers, games — had to **hardcode these sequences** directly into their source. Adding support for a new terminal meant modifying and recompiling the program. By the late 1970s, dozens of incompatible terminal models were in use across universities and corporations. The situation was untenable.

### 1.3 The ITS Inspiration

An elegant solution had already been prototyped, though in a different ecosystem. At MIT, the **Incompatible Timesharing System (ITS)**, developed primarily by the AI Laboratory beginning in the mid-1960s, had pioneered device-independent terminal output. Programs on ITS generated generic commands like "clear screen" or "move cursor," and the system automatically translated them into the appropriate character sequences for whatever terminal the user had connected. This concept of a **terminal data store** — a database of terminal capabilities separate from application logic — would prove prophetic.

---

## Chapter 2: Termcap — Bill Joy's Breakthrough (1977–1978)

### 2.1 Berkeley and the Birth of an Idea

In the fall of 1975, **Bill Joy** arrived at UC Berkeley as a graduate student, accompanied by fellow student Chuck Haley. By remarkable coincidence, Ken Thompson — co-creator of Unix — was spending a one-year sabbatical as a visiting professor at his alma mater. Thompson brought with him a tape of the latest Unix, giving Berkeley students direct access to the evolving system.

When some ADM-3A terminals with screen-addressable cursors arrived at Berkeley's Computer Science Division, Joy seized the opportunity. Working with Haley, he wrote **vi** — the visual editor — bringing full-screen editing to Unix for the first time. But Berkeley, like most universities, was cash-strapped. The lab had a motley collection of terminals: ADM-3As, Heathkit H19s, surplus DEC VT52s, and others. Joy needed vi to work on all of them.

### 2.2 The Termcap Design

Rather than maintain separate code paths for each terminal, Joy — reportedly influenced by the ITS terminal data store concept — created an abstraction layer. In **September 1977**, he developed a forerunner called **"ttycap"**. By **March 1978**, this had evolved into **termcap** (terminal capabilities), first released with **1BSD** (the First Berkeley Software Distribution). It appeared in its mature form in **3BSD** in 1979.

Termcap had two components:

**1. The database** — a flat text file, typically `/etc/termcap`, containing entries like:

```
vt100|vt100-am|dec vt100 (w/advanced video):\
        :co#80:li#24:cl=50\E[;H\E[2J:\
        :le=^H:bs:am:cm=5\E[%i%d;%dH:\
        :nd=2\E[C:up=2\E[A:\
        :ce=3\E[K:cd=50\E[J:so=2\E[7m:se=2\E[m:\
        :us=2\E[4m:ue=2\E[m:\
        :md=2\E[1m:mr=2\E[7m:mb=2\E[5m:me=2\E[m:\
        :is=\E[1;24r\E[24;1H:\
        :rs=\E>\E[?3l\E[?4l\E[?5l\E[?7h\E[?8h:\
        :ks=\E[?1h\E=:ke=\E[?1l\E>:\
        :ku=\EOA:kd=\EOB:kr=\EOC:kl=\EOD:kb=^H:\
        :ho=\E[H:k1=\EOP:k2=\EOQ:k3=\EOR:k4=\EOS:\
        :pt:sr=5\E M:vt#3:xn:\
        :sc=\E7:rc=\E8:cs=\E[%i%d;%dr:
```

Each entry was a colon-separated list of capabilities. Capability names were exactly **two characters** — `co` for columns, `li` for lines, `cl` for clear screen, `cm` for cursor motion. The `\E` represented the escape character (0x1B). Numbers after capability names (like `50` in `cl=50\E[;H\E[2J`) indicated padding — the number of milliseconds the program should wait after sending the sequence, to give slow terminals time to process it.

Entries could reference other entries using the `tc=` mechanism, enabling inheritance:

```
vt100-w|vt100-w-am|dec vt100 132 cols:\
        :co#132:li#24:rs=\E>\E[?3h\E[?4l\E[?5l\E[?8h:\
        :tc=vt100-am:
```

**2. The C library** — `-ltermcap`, providing five key functions:

```c
#include <curses.h>
#include <term.h>

/* Read the entry for terminal 'name' into buffer 'bp' (1024 bytes) */
int tgetent(char *bp, const char *name);

/* Get the numeric value of capability 'id' (-1 if absent) */
int tgetnum(const char *id);

/* Get the boolean value of capability 'id' (0 or 1) */
int tgetflag(const char *id);

/* Get the string value of capability 'id' (NULL if absent) */
char *tgetstr(const char *id, char **area);

/* Instantiate a cursor-motion string with row and column */
char *tgoto(const char *cm, int col, int row);

/* Output string 'str' with 'affcnt' lines affected, using putc function */
int tputs(const char *str, int affcnt, int (*putc)(int));
```

A typical program using termcap looked like this:

```c
#include <stdio.h>
#include <stdlib.h>
#include <curses.h>
#include <term.h>

static char termbuf[1024];
static char capbuf[1024];

int main(void) {
    char *term = getenv("TERM");
    if (!term) {
        fprintf(stderr, "TERM not set\n");
        return 1;
    }

    /* Load terminal description */
    if (tgetent(termbuf, term) != 1) {
        fprintf(stderr, "No termcap entry for %s\n", term);
        return 1;
    }

    /* Query capabilities */
    int cols = tgetnum("co");    /* number of columns */
    int lines = tgetnum("li");   /* number of lines */
    int has_am = tgetflag("am"); /* automatic margins? */

    char *area = capbuf;
    char *clear = tgetstr("cl", &area);  /* clear screen */
    char *cm = tgetstr("cm", &area);     /* cursor motion */

    /* Use them */
    if (clear)
        tputs(clear, lines, putchar);  /* clear the screen */
    if (cm) {
        char *goto_str = tgoto(cm, 10, 5);  /* move to col 10, row 5 */
        tputs(goto_str, 1, putchar);
    }

    printf("Terminal: %s (%dx%d)", term, cols, lines);
    return 0;
}
```

The `TERM` environment variable told the library which entry to look up — a convention that persists to this day, nearly 50 years later.

### 2.3 Impact and Adoption

Termcap was revolutionary. For the first time, programs could be written once and run on any supported terminal. The database could be updated independently of the programs that used it. Adding support for a new terminal required only a new entry in `/etc/termcap`, not recompilation of every full-screen application.

**Ken Arnold** — a Berkeley student and president of the Berkeley Computer Club — took the abstraction further in 1978 by creating the **curses** library (a pun on "cursor optimization"). Curses provided higher-level functions like `mvaddstr()`, `refresh()`, and window management, built on top of termcap. A common misconception is that vi used curses; in fact, the cursor-movement optimization code in curses was borrowed from vi's internals, which predated curses. Curses was formally released with **4BSD in 1980** and became famous partly through the game **Rogue**, which used it extensively.

---

## Chapter 3: Terminfo — Fixing Termcap's Flaws (1981–1984)

### 3.1 Mary Ann Horton and the Limits of Termcap

**Mary Ann Horton** (born Mark R. Horton, November 21, 1955) is one of the most important figures in Unix history, though often overlooked. A Usenet and Internet pioneer, she began developing Unix system software in 1977 at the University of Wisconsin, where she created `hed` (Horton's ed). She transferred to UC Berkeley in 1978 for her PhD, where she became deeply involved in the BSD Unix ecosystem:

- Enhanced the **vi** editor
- Expanded and maintained the **termcap** database
- Improved the **curses** library
- Created utilities including **script** (record terminal sessions), **w** (who is doing what), and **uuencode** (encode binary for email)

Through her work maintaining termcap, Horton developed an intimate understanding of its architectural limitations:

1. **Performance**: The `/etc/termcap` file was flat text, growing to 500+ KB. Finding an entry required sequential scanning from the beginning. Worse, the `tc=` inclusion mechanism — which let entries inherit from other entries — made the lookup algorithm **quadratic** on entry size, since each `tc=` reference required rescanning the file.

2. **Buffer constraints**: `tgetent()` loaded the entire entry into a fixed **1024-byte buffer**. As terminals grew more capable, entries grew longer, and some had to be artificially truncated to fit. Essential capabilities were sometimes dropped to stay under the limit.

3. **Primitive parameterization**: The `tgoto()` function could substitute two numeric parameters (row and column) into a capability string, but its mini-language was limited. Some newer terminals required more complex parameterization — three or four parameters, arithmetic operations, conditional logic — that `tgoto()` simply could not express.

4. **Cryptic names**: Two-character capability names like `cm`, `cl`, `ce`, `cd` were mnemonic only to people who already knew them. As the number of capabilities grew past 200, the namespace became crowded and confusing.

5. **No string parameters**: Termcap had no mechanism for capabilities that required string (rather than numeric) arguments.

### 3.2 From Berkeley to Bell Labs

In **1981**, Horton was recruited by **Dale Dejager** for the new **Exploratory Software Group (ESG)** at AT&T Bell Labs in Columbus, Ohio. Her mandate was to bring the best parts of Berkeley Unix to the System V lineage. At Bell Labs, she undertook a ground-up redesign of terminal capability handling, producing **terminfo** between 1981 and 1982.

The key design decisions were:

**Compiled binary format**: Instead of parsing text at runtime, terminfo entries were compiled by a tool called `tic` (terminfo compiler) into a compact binary format. Lookup was reduced from sequential text scanning to a single file open — the compiled entries were stored in a directory hierarchy (`/usr/share/terminfo/x/xterm`), indexed by the first character of the terminal name.

**Longer, readable names**: The cryptic two-character names of termcap were replaced with full words. `cm` became `cup` (cursor position), `cl` became `clear`, `ce` became `el` (erase line), `cd` became `ed` (erase display). The terminfo specification defined over **400 standard capabilities**, up from termcap's roughly 200.

**Stack-based parameter language**: The primitive `tgoto()` was replaced by `tparm()`, which used a powerful stack-based expression language. Parameters were pushed onto a stack and manipulated with operators:

```
%p1    Push parameter 1
%p2    Push parameter 2
%d     Pop and print as decimal
%c     Pop and print as character
%s     Pop and print as string
%+     Pop two, push sum
%-     Pop two, push difference
%*     Pop two, push product
%/     Pop two, push quotient
%m     Pop two, push modulus
%i     Increment parameters 1 and 2 (for 1-based terminals)
%?     Begin conditional (if)
%t     Then
%e     Else
%;     End conditional
```

For example, the VT100 cursor-motion capability in terminfo source format:

```
cup=\E[%i%p1%d;%p2%dH,
```

This reads: "Send ESC [, then increment both parameters by 1 (%i — because VT100 uses 1-based coordinates), push parameter 1 and print as decimal, send semicolon, push parameter 2 and print as decimal, send H."

Compare this to the termcap equivalent: `cm=5\E[%i%d;%dH` — superficially similar, but the terminfo version is more explicit and the parameter language far more capable.

**Larger entry size**: The compiled format allowed entries up to **4096 bytes** (later extended), and the source format had no practical limit.

### 3.3 Release and Adoption

Terminfo shipped with **Unix System V Release 2 (SVR2) in 1984**, along with a new curses library that Horton had written with an improved screen-update algorithm. This curses could update the screen efficiently by detecting inserted and deleted lines and characters, rather than redrawing large portions of the display.

The Unix world was now split:

- **BSD systems** (4.2BSD, 4.3BSD, and derivatives): continued using termcap and the original BSD curses
- **System V systems** (SVR2, SVR3, SVR4): used terminfo and the new AT&T curses

This split would persist for over a decade, creating compatibility headaches and motivating standardization efforts.

---

## Chapter 4: The Terminfo Binary Format — An Architectural Deep Dive

### 4.1 Compilation Pipeline

The terminfo system uses a source-to-binary compilation model:

```
terminfo source (.ti files)
        │
        ▼
   tic (compiler)
        │
        ▼
compiled binary files in /usr/share/terminfo/
        │
        ▼
   applications (via -lcurses or -ltinfo)
```

The reverse path is also supported: `infocmp` decompiles binary entries back to human-readable source. The tools `captoinfo` and `infotocap` (actually the same binary as `tic`, behavior selected by argv[0]) convert between termcap and terminfo source formats.

### 4.2 Binary File Structure

Each compiled terminfo entry is a single file with six sections, laid out sequentially:

```
┌─────────────────────────────────────────┐
│ HEADER (12 bytes)                       │
│   magic number (2 bytes): 0432 octal    │
│   names size (2 bytes)                  │
│   boolean count (2 bytes)               │
│   number count (2 bytes)                │
│   string offset count (2 bytes)         │
│   string table size (2 bytes)           │
├─────────────────────────────────────────┤
│ TERMINAL NAMES (variable)               │
│   pipe-separated names, NUL-terminated  │
├─────────────────────────────────────────┤
│ BOOLEAN FLAGS (1 byte each)             │
│   0x00 = absent, 0x01 = present         │
├─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─┤
│ [padding byte if needed for alignment]  │
├─────────────────────────────────────────┤
│ NUMBERS (2 bytes each, little-endian)   │
│   0xFFFF = absent, else value           │
├─────────────────────────────────────────┤
│ STRING OFFSETS (2 bytes each)           │
│   0xFFFF = absent, else offset into     │
│   string table                          │
├─────────────────────────────────────────┤
│ STRING TABLE (variable)                 │
│   NUL-terminated strings packed         │
│   sequentially                          │
└─────────────────────────────────────────┘
```

**Key architectural details:**

- **Magic number**: Octal 0432 (decimal 282) identifies the legacy format. The extended format (ncurses 6.1+, January 2018) uses octal 01036 (decimal 542) with 32-bit numbers.

- **Byte order**: All multi-byte integers are **little-endian** (least significant byte first): `value = second_byte × 256 + first_byte`. This is a legacy of the PDP-11 architecture on which Unix was developed.

- **Alignment padding**: A null byte is inserted between the Boolean section and the Numbers section if necessary to ensure the Numbers section begins on an **even byte boundary** — another PDP-11 relic, as that architecture required 16-bit values to be word-aligned.

- **Absent values**: The value -1 (0xFFFF in 16-bit, 0xFFFFFFFF in 32-bit) consistently indicates "capability not present."

### 4.3 Reading a Terminfo Binary in C

Here is a minimal C program that reads and parses a compiled terminfo file:

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <string.h>

struct terminfo_header {
    int16_t magic;
    int16_t names_size;
    int16_t bool_count;
    int16_t num_count;
    int16_t str_count;
    int16_t str_table_size;
};

int main(int argc, char *argv[]) {
    if (argc != 2) {
        fprintf(stderr, "Usage: %s <terminfo-file>\n", argv[0]);
        return 1;
    }

    FILE *f = fopen(argv[1], "rb");
    if (!f) { perror("fopen"); return 1; }

    struct terminfo_header hdr;
    fread(&hdr, sizeof(hdr), 1, f);

    printf("Magic:        0%o (%s)\n", hdr.magic,
           hdr.magic == 0432 ? "legacy" :
           hdr.magic == 01036 ? "extended" : "unknown");
    printf("Names size:   %d bytes\n", hdr.names_size);
    printf("Booleans:     %d\n", hdr.bool_count);
    printf("Numbers:      %d\n", hdr.num_count);
    printf("Strings:      %d\n", hdr.str_count);
    printf("String table: %d bytes\n", hdr.str_table_size);

    /* Read terminal names */
    char *names = malloc(hdr.names_size);
    fread(names, 1, hdr.names_size, f);
    printf("Names:        %s\n", names);

    /* Read boolean flags */
    uint8_t *bools = malloc(hdr.bool_count);
    fread(bools, 1, hdr.bool_count, f);

    /* Skip padding for alignment */
    int pos = sizeof(hdr) + hdr.names_size + hdr.bool_count;
    if (pos % 2 != 0) fgetc(f);

    /* Read numeric values */
    int num_bytes = (hdr.magic == 01036) ? 4 : 2;
    int32_t *nums = calloc(hdr.num_count, sizeof(int32_t));
    for (int i = 0; i < hdr.num_count; i++) {
        if (num_bytes == 2) {
            int16_t v; fread(&v, 2, 1, f);
            nums[i] = v;
        } else {
            fread(&nums[i], 4, 1, f);
        }
    }

    /* Read string offsets */
    int16_t *str_offsets = malloc(hdr.str_count * sizeof(int16_t));
    fread(str_offsets, sizeof(int16_t), hdr.str_count, f);

    /* Read string table */
    char *str_table = malloc(hdr.str_table_size);
    fread(str_table, 1, hdr.str_table_size, f);

    /* Print first few capabilities as demonstration */
    printf("\nSample boolean flags (first 5):\n");
    const char *bool_names[] = {
        "auto_left_margin", "auto_right_margin",
        "no_esc_ctlc", "ceol_standout_glitch",
        "eat_newline_glitch"
    };
    for (int i = 0; i < 5 && i < hdr.bool_count; i++)
        printf("  %-25s = %s\n", bool_names[i],
               bools[i] ? "true" : "false");

    printf("\nSample numeric values (first 3):\n");
    const char *num_names[] = {"columns", "init_tabs", "lines"};
    for (int i = 0; i < 3 && i < hdr.num_count; i++) {
        if (nums[i] == -1) printf("  %-25s = (absent)\n", num_names[i]);
        else printf("  %-25s = %d\n", num_names[i], nums[i]);
    }

    printf("\nSample string capabilities (first 5 present):\n");
    const char *str_names[] = {
        "back_tab", "bell", "carriage_return",
        "change_scroll_region", "clear_all_tabs"
    };
    int shown = 0;
    for (int i = 0; i < hdr.str_count && shown < 5; i++) {
        if (str_offsets[i] != -1) {
            printf("  %-25s = \"", str_names[i < 5 ? i : 4]);
            char *s = str_table + str_offsets[i];
            while (*s) {
                if (*s == '\033') printf("\\E");
                else if (*s < 32) printf("^%c", *s + 64);
                else putchar(*s);
                s++;
            }
            printf("\"\n");
            shown++;
        }
    }

    free(names); free(bools); free(nums);
    free(str_offsets); free(str_table);
    fclose(f);
    return 0;
}
```

### 4.4 Storage Organization

Compiled entries live in a two-level directory hierarchy:

```
/usr/share/terminfo/
├── a/
│   ├── adm3a
│   ├── ansi
│   └── ...
├── v/
│   ├── vt100
│   ├── vt220
│   └── ...
├── x/
│   ├── xterm
│   ├── xterm-256color
│   └── ...
└── ...
```

The first level is the first character of the terminal name. This simple hashing avoids filesystem performance issues from directories with thousands of entries.

The library searches for entries in this order:

1. Directory named by `$TERMINFO` environment variable
2. `$HOME/.terminfo`
3. Directories listed in `$TERMINFO_DIRS` (colon-separated)
4. Compiled-in system directories
5. `/usr/share/terminfo` (or `/etc/terminfo` on some systems)

### 4.5 Source Format

Terminfo source uses a clean, readable syntax. Here is an annotated excerpt for xterm:

```terminfo
# Terminfo source for xterm (simplified)
xterm-256color|xterm with 256 colors,

    # Boolean capabilities
    am,                    # automatic margins (line wrap)
    bce,                   # back color erase
    ccc,                   # can change color definitions
    km,                    # has a meta key
    mc5i,                  # printer won't echo on screen
    mir,                   # safe to move while in insert mode
    msgr,                  # safe to move while in standout mode
    xenl,                  # newline ignored after 80 cols

    # Numeric capabilities
    colors#256,            # maximum number of colors
    cols#80,               # number of columns
    it#8,                  # tabs initially every 8 spaces
    lines#24,              # number of lines
    pairs#32767,           # maximum number of color pairs

    # String capabilities
    clear=\E[H\E[2J,       # clear screen and home cursor
    cup=\E[%i%p1%d;%p2%dH, # cursor position (row, col)
    cuf1=\E[C,             # cursor forward one
    cub1=^H,               # cursor back one (backspace)
    cuu1=\E[A,             # cursor up one
    cud1=^J,               # cursor down one (linefeed)
    el=\E[K,               # erase to end of line
    ed=\E[J,               # erase to end of display
    smso=\E[7m,            # enter standout mode (reverse)
    rmso=\E[27m,           # exit standout mode
    smul=\E[4m,            # enter underline mode
    rmul=\E[24m,           # exit underline mode
    bold=\E[1m,            # enter bold mode
    sgr0=\E[m,             # turn off all attributes
    setaf=\E[%?%p1%{8}%<%t3%p1%d%e%p1%{16}%<%t9%p1%{8}%-%d%e38;5;%p1%d%;m,
    setab=\E[%?%p1%{8}%<%t4%p1%d%e%p1%{16}%<%t10%p1%{8}%-%d%e48;5;%p1%d%;m,
```

The `setaf` (set ANSI foreground) capability for 256-color support demonstrates the power of the stack-based parameter language. It reads:

- If parameter 1 < 8: use `\E[3<n>m` (standard ANSI color)
- Else if parameter 1 < 16: use `\E[9<n-8>m` (bright ANSI color)
- Else: use `\E[38;5;<n>m` (extended 256-color)

---

## Chapter 5: The ncurses Project — Unifying the Unix World (1982–Present)

### 5.1 pcurses: The Seed (1982–1986)

In approximately 1982, **Pavel Curtis** at Cornell University wrote **pcurses** — a freeware clone of System V curses for BSD systems. Curtis placed his work in the public domain. His makefile already built the library as `libncurses.a` ("new curses") and `libdcurses.a` ("debugging curses"), establishing the name that would endure.

Several artifacts from pcurses survive in modern ncurses: the header filename `ncurses.h`, the `Caps` file describing capabilities, and Awk scripts like `MKcaptab.awk` and `MKnames.awk`. In an ironic twist, AT&T adopted the `tic` program from pcurses for inclusion in System V Release 2 — Curtis's free code became part of the proprietary system.

A complete pcurses posting appeared on the Usenet newsgroup `comp.sources.unix` in **December 1986**.

### 5.2 ncurses 1.x: Linux Arrives (1991–1995)

**Zeyd Ben-Halim** took over pcurses development in late 1991. He cleaned up the code (ANSI function prototypes, reformatting, bug fixes), ported it to the nascent Linux operating system, and re-issued it as **ncurses 1.8.1 in November 1993**. This was the first public release under the ncurses name.

**Eric S. Raymond** then drove development through version **1.8.8 (mid-1995)**, contributing extensively:

- Man pages and documentation
- Utility programs: `infocmp`, `tput`, `clear`, `captoinfo`, `tset`, `toe`
- Most of the `tic` compiler
- Cursor-movement and scroll-pack optimization
- Mouse interface and xterm mouse support
- The ncurses test suite
- Form and menu libraries (written by **Juergen Pfeifer**, integrated by Raymond in August 1995)

### 5.3 Thomas Dickey's Era (1996–Present)

**Thomas E. Dickey** began contributing to ncurses in **March 1995**, initially motivated by making System V-style curses support resizable terminal windows (as in xterm). He found ncurses 1.8.1 "too immature — dumped core, was not portable, etc." and set about fixing it.

After Florian La Roche served briefly as maintainer (~1 year), Dickey resumed the role and has been the **sole continuous maintainer since 1996** — a span of 30 years as of 2026. His contributions are vast:

- Ported ncurses to dozens of ANSI/POSIX Unix systems
- Implemented wide/multibyte character support (ncurses 5.3, October 2002)
- Added user-defined terminal capabilities with `tic -x` (ncurses 5.0, October 1999)
- Maintained the terminfo.src master database (more current than Raymond's separate copy)
- Implemented 256-color support (ncurses 6.0, August 2015)
- Created the extended 32-bit numeric format (ncurses 6.1, January 2018)
- Maintained xterm and its terminfo entries
- As of 2025, nearly 290 contributors are recorded in the ncurses changelog

### 5.4 Using ncurses: A Modern Example

Here is a complete program demonstrating ncurses and its terminfo integration:

```c
#include <ncurses.h>
#include <string.h>

int main(void) {
    /* Initialize — this reads TERM, loads terminfo, sets up screen */
    initscr();
    
    if (has_colors()) {
        start_color();
        use_default_colors();
        init_pair(1, COLOR_GREEN, -1);
        init_pair(2, COLOR_RED, -1);
        init_pair(3, COLOR_CYAN, -1);
    }

    cbreak();             /* disable line buffering */
    noecho();             /* don't echo typed characters */
    keypad(stdscr, TRUE); /* enable function key reading */
    curs_set(0);          /* hide cursor */

    /* Query terminal capabilities (terminfo under the hood) */
    int rows, cols;
    getmaxyx(stdscr, rows, cols);

    /* Draw a box */
    attron(COLOR_PAIR(3));
    box(stdscr, 0, 0);
    attroff(COLOR_PAIR(3));

    /* Display terminal info */
    const char *term = getenv("TERM");
    attron(COLOR_PAIR(1) | A_BOLD);
    mvprintw(2, 4, "Terminal: %s", term ? term : "(unknown)");
    mvprintw(3, 4, "Size: %d x %d", cols, rows);
    mvprintw(4, 4, "Colors: %d", COLORS);
    mvprintw(5, 4, "Color pairs: %d", COLOR_PAIRS);
    attroff(COLOR_PAIR(1) | A_BOLD);

    /* Show some capabilities */
    attron(COLOR_PAIR(2));
    mvprintw(7, 4, "Capabilities from terminfo:");
    attroff(COLOR_PAIR(2));
    mvprintw(8, 4, "  has_colors:  %s", has_colors() ? "yes" : "no");
    mvprintw(9, 4, "  can_change:  %s", can_change_color() ? "yes" : "no");
    mvprintw(10, 4, "  has_mouse:   %s", has_mouse() ? "yes" : "no");

    mvprintw(rows - 2, 4, "Press any key to exit...");
    refresh();

    getch();
    endwin();
    return 0;
}
```

Compile and run:
```bash
gcc -o terminfo_demo terminfo_demo.c -lncurses
./terminfo_demo
```

### 5.5 The Low-Level terminfo API

ncurses also exposes a lower-level terminfo API (in `-ltinfo` or `-lncurses`) for programs that need terminal control without full curses window management:

```c
#include <curses.h>
#include <term.h>
#include <stdio.h>

int main(void) {
    /* Set up terminal — reads TERM, loads terminfo */
    setupterm(NULL, fileno(stdout), NULL);

    /* Query capabilities by their terminfo names */
    int cols = tigetnum("cols");
    int colors = tigetnum("colors");
    int has_meta = tigetflag("km");
    char *clear = tigetstr("clear");
    char *cup = tigetstr("cup");
    char *bold = tigetstr("bold");
    char *sgr0 = tigetstr("sgr0");

    /* Use tparm to instantiate parameterized strings */
    if (clear) putp(clear);

    if (cup) {
        /* Move to row 5, column 10 */
        char *move = tparm(cup, 5, 10);
        putp(move);
    }

    if (bold) putp(bold);
    printf("Hello from row 5, col 10!");
    if (sgr0) putp(sgr0);

    printf("\n\nTerminal has %d columns and %d colors\n", cols, colors);
    printf("Meta key: %s\n", has_meta ? "yes" : "no");

    return 0;
}
```

The `tigetnum()`, `tigetflag()`, and `tigetstr()` functions are the terminfo equivalents of termcap's `tgetnum()`, `tgetflag()`, and `tgetstr()`, but use the longer terminfo capability names. `tparm()` replaces `tgoto()` with full stack-machine expressiveness. `putp()` is a convenience wrapper around `tputs()`.

---

## Chapter 6: Standardization — Bringing Order to Chaos (1984–2008)

### 6.1 The Standards Landscape

The termcap/terminfo split was part of a larger fragmentation in the Unix world. Multiple standardization efforts attempted to reconcile BSD and System V:

- **1984**: The X/Open Company consortium was established; the `/usr/group` published the 1984 standard (a precursor to POSIX)
- **1985**: AT&T published the **System V Interface Definition (SVID)**, which included terminfo
- **1988**: IEEE published **POSIX.1-1988** (IEEE 1003.1); terminfo achieved formal recognition through **X/Open Portability Guide Issue 3 (XPG3)**
- **1995**: **X/Open Curses, Issue 4** was published
- **1996**: X/Open merged with the Open Software Foundation (OSF) to form **The Open Group**
- **1997**: **X/Open Curses, Issue 4 Version 2** was published as part of the Single UNIX Specification Version 1 (SUSv1/UNIX 95)
- **2001**: **POSIX.1-2001 / Single UNIX Specification Version 3 (SUSv3)** introduced two conformance tiers: baseline POSIX conformance and XSI conformance (which includes curses). XSI-conformant systems can be branded **UNIX 03**. The standard specifies **372 curses functions** and 3 header files.
- **2008**: **POSIX.1-2008 / SUSv4** included **X/Open Curses Issue 7** as a separate volume

### 6.2 What the Standards Cover (and Don't)

The XSI Curses standard (XCURSES) is modeled on **Unix System V Release 4.0 (SVr4)** curses. It standardizes:

- The curses library API (372 functions)
- The terminfo source format and capability names
- The `TERM` environment variable convention

Notably, it does **not** standardize:

- The compiled (binary) terminfo format
- The `tic` or `infocmp` utilities
- User-defined capabilities
- Implementation-specific extensions

This means the binary format varies between implementations (e.g., ncurses vs. Solaris curses), though they are largely compatible in practice due to ncurses' dominance.

### 6.3 ncurses as De Facto Standard

In **1995**, BSD maintainer **Keith Bostic** officially deprecated the original BSD curses library in favor of ncurses, acknowledging that the System V / terminfo approach had won. Today:

- **Linux**: ncurses is the universal curses/terminfo implementation
- **FreeBSD, OpenBSD**: use ncurses as their system curses library
- **NetBSD**: uses its own curses implementation but the ncurses terminfo database
- **macOS**: ships a (sometimes outdated) version of ncurses
- **Solaris 11**: uses its own curses but imports the ncurses terminfo database

---

## Chapter 7: Modern Terminfo — Challenges and the Future (2015–Present)

### 7.1 The Color Evolution

Terminal color support has evolved through distinct eras, each reflected in terminfo:

**8/16 colors (1980s–1990s)**: The basic ANSI color set. Terminfo capabilities `setaf` (set foreground) and `setab` (set background) with parameter values 0–7 for standard colors, 8–15 for bright variants.

**256 colors (2003+)**: Thomas Dickey added 256-color support to xterm in 2003, using the `\E[38;5;<n>m` (foreground) and `\E[48;5;<n>m` (background) sequences. The `xterm-256color` terminfo entry formalized this with the complex parameterized `setaf`/`setab` strings shown earlier. The 256-color palette consists of:
- Colors 0–7: standard ANSI
- Colors 8–15: bright ANSI
- Colors 16–231: 6×6×6 color cube
- Colors 232–255: 24-step grayscale

**True color / 24-bit (2015+)**: Modern terminals support 16 million colors via `\E[38;2;R;G;Bm`. ncurses 6.0 (August 2015) began supporting this, and the "RGB" boolean capability in terminfo signals direct color support. However, the terminfo parameterized string for true color becomes extremely complex, and many applications bypass terminfo entirely for 24-bit color, emitting the escape sequences directly.

### 7.2 The TERM Identity Crisis

The most pressing modern problem with terminfo is the **TERM environment variable**:

**The `xterm-256color` hack**: Most modern terminal emulators — Alacritty, WezTerm, iTerm2, and many others — set `TERM=xterm-256color` even though they are not xterm. They do this because:

1. The `xterm-256color` terminfo entry is universally installed
2. Their capabilities are a superset of xterm's (or close enough)
3. Many applications have hardcoded special-case behavior for TERM values starting with "xterm"

This creates a vicious cycle: applications special-case xterm, so terminals must claim to be xterm, which encourages more special-casing.

**Custom TERM values and their problems**: Some newer terminals have tried to break the cycle:

- **Ghostty** uses `TERM=xterm-ghostty`. Its terminfo entry was added to ncurses 6.5 (December 2024), but ncurses ships it as `ghostty` (without the `xterm-` prefix), while Ghostty uses the prefix for compatibility.
- **Kitty** ships its own `xterm-kitty` terminfo entry
- **WezTerm** defaults to `xterm-256color` but offers an optional `wezterm` TERM definition

**The SSH problem**: Custom TERM values break spectacularly over SSH, because remote hosts lack the corresponding terminfo entries. When you SSH into a server with `TERM=xterm-ghostty`, the remote system has never heard of that terminal and falls back to a dumb terminal mode or errors out. Solutions include:

```bash
# Manual: pipe compiled terminfo to remote host
infocmp | ssh remote-host 'tic -x -'

# Ghostty v1.2.0+: automatic terminfo installation
# (built-in ssh-terminfo feature)

# Kitty: integrated SSH wrapper
kitten ssh remote-host
```

### 7.3 Beyond Terminfo: The Query Approach

A growing movement questions whether terminfo — a 45-year-old static database approach — is still the right architecture for modern terminal applications.

**The case for querying**: Some TUI frameworks, notably **vaxis** (a Go library), bypass terminfo entirely. Instead of looking up capabilities in a database, they query the terminal directly at runtime using escape sequences:

```
# Query: "What is your terminal type?"
\E[>0c        → Device Attributes response

# Query: "Do you support 256 colors?"
\E]4;255;?\E\\  → reports color 255 if supported

# Query: "What is your background color?"
\E]11;?\E\\    → reports current background
```

Advantages of querying:
- Works regardless of TERM value
- Works over SSH without installing terminfo
- Detects actual capabilities, not declared ones

Disadvantages:
- Not all terminals support all queries
- Adds startup latency (round-trip time)
- No query exists for some capabilities

**De facto standardization**: In practice, the vast majority of escape sequences used by modern applications (ANSI colors, cursor movement, mouse tracking, bracketed paste) are identical across all modern terminal emulators. The xterm sequences have become a de facto standard, making terminfo lookup less necessary for common operations.

**Enduring value**: Terminfo remains essential for:
- `TERM=dumb` — signaling minimal capability (used in Emacs shell buffers, CI pipelines, etc.)
- Legacy terminal support
- Formal capability discovery in portable software
- The `tput` utility for shell scripts:

```bash
# Shell scripting with tput (uses terminfo internally)
bold=$(tput bold)
red=$(tput setaf 1)
reset=$(tput sgr0)
echo "${bold}${red}Error:${reset} something went wrong"

# Query terminal dimensions
cols=$(tput cols)
lines=$(tput lines)
```

---

## Chapter 8: Timeline Summary

| Year | Event |
|------|-------|
| 1969 | Unix created at Bell Labs; teletype-only interface |
| ~1975 | CRT terminals proliferate; escape-sequence chaos begins |
| 1977 | Bill Joy creates "ttycap" at UC Berkeley |
| 1978 | Termcap released with 1BSD; Ken Arnold creates curses |
| 1979 | Termcap matures in 3BSD |
| 1980 | Curses released with 4BSD |
| 1981 | Mary Ann Horton moves to Bell Labs, begins terminfo design |
| 1982 | Pavel Curtis writes pcurses at Cornell (seeds of ncurses) |
| 1984 | Terminfo ships with Unix System V Release 2 |
| 1986 | pcurses posted to comp.sources.unix |
| 1988 | Terminfo formalized in X/Open XPG3 |
| 1991 | Zeyd Ben-Halim begins ncurses development |
| 1993 | ncurses 1.8.1 released (first public release) |
| 1995 | Keith Bostic deprecates BSD curses in favor of ncurses |
| 1996 | Thomas Dickey becomes ncurses maintainer (holds role to this day) |
| 1999 | ncurses 5.0: user-defined capabilities (`tic -x`) |
| 2001 | POSIX.1-2001/SUSv3: curses/terminfo in XSI standard |
| 2002 | ncurses 5.3: wide/multibyte character support |
| 2003 | xterm adds 256-color support |
| 2015 | ncurses 6.0: 256-color ABI, true-color beginnings |
| 2018 | ncurses 6.1: extended 32-bit numeric format (magic 01036) |
| 2020 | ncurses 6.2: copyright returns from FSF to Dickey |
| 2024 | ncurses 6.5: modern terminal entries (Ghostty, etc.) |
| 2025–26 | Ongoing debate: terminfo vs. runtime capability querying |

---

## References and Further Reading

1. **terminfo(5)** — Linux manual page (`man 5 terminfo`)
2. **term(5)** — compiled terminfo binary format (`man 5 term`)
3. **ncurses FAQ** — Thomas Dickey, https://invisible-island.net/ncurses/ncurses.faq.html
4. **"Screen Updating and Cursor Movement Optimization"** — Ken Arnold, UC Berkeley, 1977
5. **"A Career in Computing: Unix and Linux"** — Mary Ann Horton, https://maryannhorton.com/
6. **"Twenty Years of Berkeley Unix"** — Marshall Kirk McKusick, O'Reilly Open Sources
7. **"The TTY demystified"** — Linus Åkesson, https://www.linusakesson.net/programming/tty/
8. **X/Open Curses, Issue 7** — The Open Group, 2008
9. **ncurses source and documentation** — https://invisible-island.net/ncurses/
10. **"State of the Terminal"** — Gregory Anders, https://gpanders.com/blog/state-of-the-terminal/
11. **Text-Terminal-HOWTO** — David S. Lawyer, The Linux Documentation Project

---

*This tutorial covers the complete arc of terminal capability handling in Unix — from hardcoded escape sequences in the 1970s, through Bill Joy's termcap revolution, Mary Ann Horton's terminfo redesign, the ncurses unification project, standardization through POSIX/XSI, to the modern debates about whether a 45-year-old database approach still serves us well. The answer, as with most things in Unix, is nuanced: terminfo is showing its age in some areas, but its core insight — separating terminal descriptions from application logic — remains as valid today as when Bill Joy first had the idea in a Berkeley computer lab in 1977.*
