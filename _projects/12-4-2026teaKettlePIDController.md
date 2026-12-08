#!/usr/bin/env python3
"""Prepare a local, reviewable tea-kettle project update; never push or merge."""
import argparse
import hashlib
from pathlib import Path
import re
import subprocess
import sys
from urllib.request import Request, urlopen

SOURCE = 'Cornell-MAE-UG/fa25-portfolio-kec248'
REV = 'b82f249ad3a5729e81a6f1684273ad205bd5c1f4'
DEST = 'cornell-mae-ug/fa26-portfolio-sws229'
BRANCH = 'tea-kettle-match-kate'
PROJECT = '_projects/12-4-2026teaKettlePIDController.md'
FILES = {
    '_projects/tea-kettle-temperature-control.md': '9043967c9f9eaaed5be884d225aba606ad37aeaf',
    'assets/kettle-simulator.html': 'e462053be304ab1c9ad90016c8650c19d4ebbb06',
    'assets/images/kettle-control.svg': '606e1d2dd4b22f53a251364db9df24c0b50bb92e',
    '_layouts/default.html': '786205258d8134099996f7c463c1b0e566c11161',
    '_layouts/project.html': '92957cd96c0ac22d0050a76e9baa0a4d87dacc21',
    '_sass/custom.scss': '5a271b4961bf075b32468ffc3986f7e48872d20f',
    'assets/css/main.scss': '27f05ac4883384ced9dd04d32dd5248e8adebd8e',
}

def git(*args, cwd=None):
    p = subprocess.run(['git', *args], cwd=cwd, text=True, capture_output=True)
    if p.returncode:
        raise RuntimeError(f'git {" ".join(args)} failed: {p.stderr.strip() or p.stdout.strip()}')
    return p.stdout.strip()

def blob_hash(data):
    return hashlib.sha1(b'blob ' + str(len(data)).encode('ascii') + b'\0' + data).hexdigest()

def fetch(path):
    url = f'https://raw.githubusercontent.com/{SOURCE}/{REV}/{path}'
    request = Request(url, headers={'User-Agent': 'tea-kettle-source-sync/1.0'})
    with urlopen(request, timeout=45) as response:
        data = response.read()
    actual = blob_hash(data)
    if actual != FILES[path]:
        raise RuntimeError(f'Unexpected Git blob for {path}: {actual}; expected {FILES[path]}. No files written.')
    print(f'Verified source: {path}', flush=True)
    return data

def replace_once(text, old, new):
    if text.count(old) != 1:
        raise RuntimeError(f'Expected exactly one occurrence of {old!r}; found {text.count(old)}')
    return text.replace(old, new, 1)

def make_changes(source):
    def s(path): return source[path].decode('utf-8')
    def b(text): return text.encode('utf-8')
    report = s('_projects/tea-kettle-temperature-control.md')
    report = replace_once(report, 'layout: project', 'layout: kettle-reference-project')
    report = replace_once(report, 'permalink: /projects/tea-kettle-temperature-control/', 'permalink: /projects/12-4-2026teaKettlePIDController/')
    report = replace_once(report, 'show_on_home: true\norder: 8\n', '')
    report += ('\n\n**Source attribution:** Shared MAE 3260 group report and interactive web simulator; '
               'web implementation adapted from [Katherine Collard’s project portfolio]'
               '(https://cornell-mae-ug.github.io/fa25-portfolio-kec248/projects/tea-kettle-temperature-control/). '
               f'[Original source revision](https://github.com/{SOURCE}/tree/{REV}).\n')
    # Isolate Kate's presentation in two new Jekyll layouts and a new stylesheet.
    # The shared layouts, global theme and site configuration are not modified.
    default = replace_once(s('_layouts/default.html'), "{{ '/assets/css/main.css' | relative_url }}", "{{ '/assets/css/kettle-reference.css' | relative_url }}")
    project_layout = replace_once(s('_layouts/project.html'), 'layout: default', 'layout: kettle-reference-default')
    css = s('assets/css/main.scss')
    css = replace_once(css, "$color_scheme: '{{ site.color_scheme }}';", "$color_scheme: 'light';")
    css = replace_once(css, '@import "custom";', '@import "kettle-reference";')
    simulator = source['assets/kettle-simulator.html']
    # Check actual source structure, not approximated plot values.
    for view in ('baseline', 'sweeps', 'ideal', 'tuning'):
        if f'?view={view}' not in report or f'id="{view}"'.encode() not in simulator:
            raise RuntimeError(f'Missing simulator view {view}')
    if report.count('data:image/jpeg;base64,') != 8:
        raise RuntimeError('The expected eight embedded report figures are missing.')
    if len(re.findall(r'<iframe\b', report)) != 4:
        raise RuntimeError('Expected four report iframes.')
    if 'MathJax' not in default or 'tex-svg.js' not in default:
        raise RuntimeError('Expected reference MathJax configuration is missing.')
    return {
        PROJECT: b(report),
        'assets/kettle-simulator.html': simulator,
        'assets/images/kettle-control.svg': source['assets/images/kettle-control.svg'],
        '_layouts/kettle-reference-default.html': b(default),
        '_layouts/kettle-reference-project.html': b(project_layout),
        '_sass/kettle-reference.scss': source['_sass/custom.scss'],
        'assets/css/kettle-reference.scss': b(css),
    }

def main():
    p = argparse.ArgumentParser(description=__doc__)
    p.add_argument('--repo', default='.', help='Path to your local portfolio checkout')
    p.add_argument('--dry-run', action='store_true', help='Verify and list changes without writing or branching')
    args = p.parse_args()
    root = Path(git('rev-parse', '--show-toplevel', cwd=args.repo))
    remote = git('remote', 'get-url', 'origin', cwd=root).lower().rstrip('/')
