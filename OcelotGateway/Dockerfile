FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY OcelotGateway/OcelotGateway.csproj OcelotGateway/
RUN dotnet restore OcelotGateway/OcelotGateway.csproj
COPY OcelotGateway/ OcelotGateway/
RUN dotnet publish OcelotGateway/OcelotGateway.csproj -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS runtime
WORKDIR /app
EXPOSE 8080
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "OcelotGateway.dll"]
