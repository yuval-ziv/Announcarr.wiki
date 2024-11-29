There are multiple ways to install and run Announcarr.

## Docker Compose
1. Download the supplied [Compose File](../../blob/master/docker-compose.yml) and the [Environment Variables File](../../blob/master/defaults.env).
2. Rename `defaults.env` to `.env` and configure all the different integrations, webhooks and exporters.
3. Run the compose file.

## Docker run
1. Download the [Environment Variables File](../../blob/master/defaults.env).
2. Rename `defaults.env` to `.env` and configure all the different integrations, webhooks and exporters.
3. Run the following command:
```bash
docker run --name announcarr --env-file .env -p 8080:8080 --restart unless-stopped ghcr.io/yuval-ziv/announcarr:master
```

## Build from source
### Prerequisites
- Install [.NET 9 SDK](https://dotnet.microsoft.com/en-us/download/dotnet/9.0#:~:text=SDK%209.0.100)

### Building Announcarr
Build the project using dotnet cli
```bash
dotnet publish -c Release -r <RID> --self-contained -o ./path/to/output/directory
```
- `--self-contained` will include the .NET runtime inside the application, thus resulting in a larger file. If  you already have .NET runtime installed, remove that argument.
- `RID` - available RIDs are 'win-x64', 'win-x86', 'linux-x64', 'linux-arm', 'linux-arm64', 'osx-x64', 'osx-arm64'
Example:
```bash
dotnet publish -c Release -r linux-x64 --self-contained -o /opt/announcarr
```

### Running Announcarr
You must have [ASP.NET Core 9 runtime](https://dotnet.microsoft.com/en-us/download/dotnet/9.0#:~:text=ASP.NET%20Core%20Runtime%209.0.0,-The%20ASP.NET%20Core%20Runtime) installed, or you have used the self-contained option in the previous step.
```bash
./opt/announcarr/Announcarr
```

> [!NOTE]
> This project was developed on Windows (64-bit) so you may encounter problems.