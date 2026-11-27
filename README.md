## Dep

```text
python-evdev
```

## Estrutura

```text
~/.local/bin/
└── ds4fix

~/.config/ds4fix/
└── config.json

~/.config/environment.d/
└── 50-ds4fix.conf        (criado por apply)

~/.config/systemd/user/
└── ds4fix.service        (criado por apply)
```

## CLI

```text
ds4fix detect   detecta drift e salva configuração
ds4fix run      inicia o filtro em primeiro plano
ds4fix apply    instala persistência (systemd user service + env)
ds4fix status   mostra estado atual
ds4fix remove   remove persistência instalada
```
