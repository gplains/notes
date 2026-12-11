
---
title:ZABBIX API での template/host のエクスポート(PS1版)
---
# ZABBIX API での template/host のエクスポート(PS1版)

## 目的

- host/templateのRESTでのエクスポート

## 順序

- REST問い合わせするタネを作る

## REST問い合わせするタネを作る

- WebUI(フロントエンド) → ユーザー → APIトークン

## 実際

以下Copilot氏に書きだしてもらったコード



- 対象はZabbix 7.0
- PowerShell は7.x 系

```
#Requires -Version 7

$ExportTo = "C:\ZabbixExport"
$ApiUrl  = "https://zabbix.example.local/zabbix/api_jsonrpc.php"
$ZbxAuth = "TOKEN"

if (-not (Test-Path $ExportTo)) {
    New-Item -ItemType Directory -Path $ExportTo | Out-Null
}

function Invoke-ZbxApi {
    param(
        [string]$Method,
        [hashtable]$Params
    )

    $Body = @{
        jsonrpc = "2.0"
        method  = $Method
        params  = $Params
        auth    = $ZbxAuth
        id      = 1
    }

    Invoke-RestMethod `
        -Uri $ApiUrl `
        -Method Post `
        -ContentType "application/json-rpc" `
        -Body ($Body | ConvertTo-Json -Depth 20) `
        -SkipCertificateCheck
}

#
# Template Group Get
#
$TemplateGroups = Invoke-ZbxApi `
    -Method "templategroup.get" `
    -Params @{
        output = "extend"
        filter = @{
            name = @(
                "ORETEMPLATE",
                "ORETEMPLATE2"
            )
        }
    }

$GroupIds = $TemplateGroups.result.groupid

Write-Host "Template Groups : $($GroupIds.Count)"

#
# Template Get
#
$Templates = Invoke-ZbxApi `
    -Method "template.get" `
    -Params @{
        output   = "extend"
        groupids = @($GroupIds)
    }

$TemplateIds = $Templates.result.templateid

Write-Host "Templates : $($TemplateIds.Count)"

#
# Template Export
#
$TemplateExport = Invoke-ZbxApi `
    -Method "configuration.export" `
    -Params @{
        options = @{
            templates = @($TemplateIds)
        }
        format = "json"
    }

$TemplatePath = Join-Path $ExportTo "template.json"

$TemplateExport.result |
    ConvertFrom-Json |
    ConvertTo-Json -Depth 50 |
    Set-Content -Encoding UTF8 $TemplatePath

Write-Host "Exported : $TemplatePath"

#
# Host Get
#
$Hosts = Invoke-ZbxApi `
    -Method "host.get" `
    -Params @{
        output = "extend"
    }

$HostIds = $Hosts.result.hostid

Write-Host "Hosts : $($HostIds.Count)"

#
# Host Export
#
$HostExport = Invoke-ZbxApi `
    -Method "configuration.export" `
    -Params @{
        options = @{
            hosts = @($HostIds)
        }
        format = "json"
    }

$HostPath = Join-Path $ExportTo "host.json"

$HostExport.result |
    ConvertFrom-Json |
    ConvertTo-Json -Depth 50 |
    Set-Content -Encoding UTF8 $HostPath

Write-Host "Exported : $HostPath"
```