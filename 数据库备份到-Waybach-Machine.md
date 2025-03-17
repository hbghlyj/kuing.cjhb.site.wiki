需要手动将数据库备份到 Waybach Machine

以下 HTML 页面可查看最新备份时间
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Backup Files</title>
</head>
<body>
    <h1>Backup Files</h1>
    <table border="1" cellpadding="10">
    </table>
    <script>
        const table = document.querySelector('table');

        const addRowForBackup = (url, day) => {
            const newRow = document.createElement('tr');
            fetch(url, { cache: 'no-store' })
            .then(response => response.json())
            .then(data => {
                const closest = data.archived_snapshots.closest;
                newRow.innerHTML = `
                <td><a href="backup_${day}.sql.gz">backup_${day}.sql.gz</a></td>
                <td>` + (closest ? `
                    <a href="${closest.url}">Newest</a><br>
                    Status: ${closest.status}<br>
                    Available: ${closest.available}<br>
                    Timestamp: ${new Date(closest.timestamp.slice(0, 4), closest.timestamp.slice(4, 6) - 1, closest.timestamp.slice(6, 8), closest.timestamp.slice(8, 10), closest.timestamp.slice(10, 12), closest.timestamp.slice(12, 14)).toLocaleString()}
                    ` : 'No snapshot available') + `
                </td>
                `;
            })
            .catch(error => {
                newRow.innerHTML = `<td>Error fetching data: ${error.message}</td>`;
                console.error('Error fetching data:', error);
            });
            table.appendChild(newRow);
        };

        addRowForBackup('https://archive.org/wayback/available?url=https://kuing.cjhb.site/uc_server/data/backup_monday.sql.gz', 'Monday');
        addRowForBackup('https://archive.org/wayback/available?url=https://kuing.cjhb.site/uc_server/data/backup_wednesday.sql.gz', 'Wednesday');
        addRowForBackup('https://archive.org/wayback/available?url=https://kuing.cjhb.site/uc_server/data/backup_friday.sql.gz', 'Friday');
    </script>
</body>
</html>
```