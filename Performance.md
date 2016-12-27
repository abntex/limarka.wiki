# Performance

O tempo de execução do limarka é altamente influenciado pelo processo de compilação do Latex. Ao executar sobre um proposta genérica, sem invocar a compilação em PDF o processo demorou aproximadamente 2,5 segundos:

    $ rm xxx*
    $ time limarka --no-compila-tex

    real	0m2.457s
    user	0m2.088s
    sys	0m0.428s

Ao invocar com a compilação PDF o tempo subiu para aproximadamente 15,6 segundos:

    $ rm xxx*
    $ time limarka

    real	0m15.674s
    user	0m18.112s
    sys	0m1.732s

