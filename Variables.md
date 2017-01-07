# Introduction

Here you can find all of the information about the available variables that you can leverage to install/manage your traefik installation.

# Good to Know

* We kept the same naming and naming conventions of traefik to avoid confusion.
* All these variables can be declared in the playbook level under the `vars` key, for an example check the [docs](http://docs.ansible.com/ansible/playbooks_variables.html#variables-defined-in-a-playbook).

# traefik.toml

All of the `traefik.toml` file is done by declaring some object inside of the vars, we will go through section by section.

## Main Section 

Describing the following [section](https://docs.traefik.io/toml/#main-section)

```yml
vars:
  traefik_config:
    main_section:
      graceTimeOut: 10
      debug: false
      checkNewVersion: false
      traefikLogsFile: 'log/traefik.log'
      accessLogsFile: 'log/access.log'
      logLevel: 'ERROR'
      ProvidersThrottleDuration: '2'
      MaxIdleConnsPerHost: 200
      InsecureSkipVerify: true
```

## Entrypoints definition

Describing the following [section](https://docs.traefik.io/toml/#entrypoints-definition)

```yml
vars:
  traefik_config:
    entryPoints:
      http:
        address: ':80'
        compress: true
        auth:
          - 'test:$apr1$H6uskkkW$IgXLP6ewTrSuBkTrqE8wj/'
          - 'test2:$apr1$d9hr9HBB$4HxwgUir3HP4EsggP/QNo0'
        redirect:
          entryPoint: 'https'
          regex:
            - '^http://localhost/(.*)'
            - '^http://localhost/(a*)'
          replacement:
            - 'http://mydomain/$1'
            - 'http://mydomain/$1'
      https:
        address: ':443'
        compress: true
        MinVersion: 'VersionTLS12'
        CipherSuites:
          - 'TLS_RSA_WITH_AES_256_GCM_SHA384'
        ClientCAFiles:
          - 'tests/clientca1.crt'
          - 'tests/clientca2.crt'
        certificates:
          - { CertFile: 'integration/fixtures/https/snitest.com.cert', KeyFile: 'integration/fixtures/https/snitest.com.key' }
          - { CertFile: 'integration/fixtures/https/snitest.com.cert', KeyFile: 'integration/fixtures/https/snitest.com.key' }
```

## Retry configuration

Describing the following [section](https://docs.traefik.io/toml/#retry-configuration)

```yml
vars:
  traefik_config:
    retry:
      attempts: 3
```

## ACME (Let's Encrypt) configuration

Describing the following [section](https://docs.traefik.io/toml/#acme-lets-encrypt-configuration)

```yml
vars:
  traefik_config:
    lets_encrypt:
      email: 'test@traefik.com'
      storage: 'acme.json'
      entryPoint: 'https'
      onDemand: true
      OnHostRule: true
      caServer: 'https://acme-staging.api.letsencrypt.org/directory'
      domains:
        - { main: 'local1.com', sans: ['test.local1.com', 'test2.local.com'] }
        - { main: 'local3.com' }
        - { main: 'local4.com' }
```

## File backend

Describing the following [section](https://docs.traefik.io/toml/#file-backend)

Since the structure of this section is quite complex and will be updated quite frequently, we decided to allow you to inject your own [ansible template](http://docs.ansible.com/ansible/template_module.html)

Image we have the following structure for our playbook.

```bash
├── inventory
│   └── traefik
├── templates
│   └── rules.toml.j2
└── traefik.yml

```

Inside of `traefik.yml` we have the follow vars declared

```yml
vars:
  traefik_config
    file_backend:
      filename: 'rules.toml'
      watch: true
      template: rules.toml.j2
```

The above will tell the role to copy the template file to the conf directory with the name specified by the `filename` by default it will by the name `rules.toml` 