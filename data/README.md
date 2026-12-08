# Historical data — provisional, not official-verified
Source: https://github.com/daowa89/lottery-archive/blob/main/de/lotto_6aus49/results.csv
Source Git blob: c791bd1520c5bb9406bc12a2668231b9efa91347
Upstream repository identifies lottozahlenonline.de as its German results source.
Transformation: retain records dated through 2025-12-31, inclusive; retain original column order and empty values. Do not interpret absence of a Superzahl as zero.
Structural check: 4,973 records, 4,973 distinct dates, six distinct integers from 1 to 49 per row, no invalid Superzahl digits, 1,886 missing Superzahl entries. First date 1955-10-09; last date 2025-12-31.
These checks do not establish completeness, accuracy, or historical rule compatibility. Early Wednesday games used different rules; investigate before pooling. Do not claim regional draw results from this nationwide file.
Official cross-check sources: https://www.sachsenlotto.de/portal/zahlen-quoten/gewinnzahlen/download-archiv/gewinnzahlen_download.jsp and https://www.westlotto.de/footer-linksammlung/downloads/downloads.html . The official binary download was not accessible in the current environment. No historical model results are certified.
The upstream repository includes the following MIT notice; underlying data source rights are not independently established.

MIT License

Copyright (c) 2026 Christoph Obernosterer

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
