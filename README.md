# .NET package licences

Before you update a NuGet package, see whether its newer version comes under a different licence, and stop the build if it does.

The action lists the packages of your projects that have a newer version, asks [digitapulia.tech](https://digitapulia.tech/en/products/net-package-licences/)
for the licence of the version you use and of the newer one, and tells you which packages would change licence if you updated them —
before you update. The licence is read from NuGet's catalogue, also when it is a file inside the package.

Every package you check is also followed in your digitapulia.tech account: you can see its licence history there, and you are told
when one of its new versions changes licence.

## Usage

```yaml
- uses: actions/setup-dotnet@v6
  with:
    dotnet-version: '10.0.x'
- uses: digitapulia/net-package-licences@v1.0.0
  with:
    api-key: ${{ secrets.DIGITAPULIA_TECH_API_KEY }}
```

For the strongest guarantee, pin the action to the full commit of the release instead of its tag.

## Inputs

| Input | Default | What it does |
|---|---|---|
| `api-key` | empty | Your digitapulia.tech API key, stored as a secret. When it is empty, the check is skipped with a notice and the step succeeds. |
| `working-directory` | `.` | The folder that holds your solution or project. |
| `fail-on-change` | `true` | Stop the build when a newer version of a package changes licence. With `false`, the changes are shown as warnings. |

## Outputs

| Output | What it holds |
|---|---|
| `changes` | How many packages have a newer version with a different licence. |

The step writes a table of those packages in the job summary, and one annotation for each.

## What you need

- An API key of [.NET package licences](https://digitapulia.tech/en/products/net-package-licences/), bought on digitapulia.tech
  and created in your account there. It is sold to businesses with a VAT number in the European Union. You can try the check for
  free on the product's page first.
- The .NET SDK 7.0.200 or later on the runner, and bash, `curl` and `jq` — GitHub-hosted runners have all three.

Pull requests from forks do not receive your secrets: on those the check is skipped, and the build is not stopped.

## What the step sends to digitapulia.tech

- The identifier, the version in use and the newest version of each top-level package of your projects that has a newer version.
- Your API key, in the `Authorization` header.
- A `User-Agent` that names this action and its version. digitapulia.tech counts, per day, how many calls come from each version of
  the action, without IP addresses or the content of the calls.

It sends nothing else: no code, no file of your repository, not the repository's name. How digitapulia.tech handles data is in its
[privacy notice](https://digitapulia.tech/en/privacy/).

## Licence and terms

The code of this action is released under the [MIT licence](LICENSE). The service it calls is provided under the
[terms of use of digitapulia.tech](https://digitapulia.tech/en/terms/), which are this action's end-user licence agreement.

## Support

Write to info@digitapulia.tech. To report a vulnerability, follow the [security policy](SECURITY.md).

## The product's page

[English](https://digitapulia.tech/en/products/net-package-licences/) ·
[Italiano](https://digitapulia.tech/it/prodotti/licenze-pacchetti-net/) ·
[Español](https://digitapulia.tech/es/productos/licencias-paquetes-net/)
