# ЭТАП 1: Сборка и компиляция (полный SDK .NET 10.0)
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src

# Сначала копируем только файл проекта (ускоряет повторные сборки за счёт кэша)
COPY ["CloudShop.csproj", "./"]
RUN dotnet restore

# Копируем весь код и публикуем релизную сборку
COPY . .
RUN dotnet publish -c Release -o /app/publish

# ЭТАП 2: Лёгкий боевой образ (только среда выполнения ASP.NET 10.0)
FROM mcr.microsoft.com/dotnet/aspnet:10.0
WORKDIR /app

# Забираем скомпилированные файлы с первого этапа
COPY --from=build /app/publish .

# Открываем 80-й порт и настраиваем Kestrel
EXPOSE 80
ENV ASPNETCORE_URLS=http://+:80

# Точка входа
ENTRYPOINT ["dotnet", "CloudShop.dll"]