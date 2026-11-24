# Compatibility

| Format | Beta behavior |
| --- | --- |
| WordPerfect 5.1 and 5.1 Plus | A subset is editable. Simple formatted documents round-trip through DOS WordPerfect. The tested public 5.1 sample opens read-only. |
| WordPerfect 5.0 | The tested public sample opens read-only. Editing and explicit 5.0 export remain open. |
| WordPerfect 5.2 for Windows | Shares the original 5.x format family. X16Perfect interoperability with genuine Windows 5.2 files is unverified. |
| WordPerfect 4.2 | Import and explicit 4.2 export are pending release requirements. |
| WordPerfect 6.x | Outside release scope. |
| ASCII | Basic text imports and is editable. F10 writes WP 5.x. ASCII export and extended DOS characters remain open. |

The DOS comparison uses WordPerfect 5.1 Plus from March 21, 1994. Verified round trips preserved the document prefix and existing formatted body bytes. The public 5.0 and 5.1 sample files stayed byte-identical after attempted save. Unsupported records can cause read-only opening or rejection. [Format evidence and fixtures](https://github.com/oodler577/X16Perfect/blob/master/REFERENCE.md)

## Layout and printing

The editor supports selected margin codes, hard breaks, text colors for bold and underline, and inline Reveal Codes. Split-screen Reveal Codes and graphical page preview remain pending. Print and Printer Setup currently offer menu navigation. Tables, styles, columns, macros, mail merge, and proofreading remain incomplete. [Feature coverage](https://github.com/oodler577/X16Perfect/blob/master/COVERAGE.md)

| Banked RAM | Maximum body with a small prefix | Formatted body verified in storage tests |
| --- | --- | --- |
| 512 KiB | 240 KiB | 128 KiB |
| 2 MiB | 1,008 KiB | 512 KiB |

Formatting codes count toward the body. Prefix bytes above 8 KiB use additional whole banks. The 2 MHz interactive latency target remains unmet. Physical hardware performance is unverified. [Measured profiles](https://github.com/oodler577/X16Perfect/blob/master/COVERAGE.md#verification)
