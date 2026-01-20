<?php
require "db.php";

if ($_SERVER["REQUEST_METHOD"] === "POST") {
    $stmt = $db->prepare("INSERT INTO notes (content) VALUES (:content)");
    $stmt->execute([
        ":content" => $_POST["content"]
    ]);
}

$notes = $db->query("SELECT * FROM notes ORDER BY created_at DESC")->fetchAll(PDO::FETCH_ASSOC);
?>

<!DOCTYPE html>
<html lang="cs">
<head>
    <meta charset="UTF-8">
    <title>PHP + SQLite</title>
</head>
<body>
    <h1>Poznámky</h1>

    <form method="post">
        <textarea name="content" required></textarea><br><br>
        <button type="submit">Uložit</button>
    </form>

    <h2>Uložené poznámky</h2>
    <ul>
        <?php foreach ($notes as $note): ?>
            <li><?= htmlspecialchars($note["content"]) ?></li>
        <?php endforeach; ?>
    </ul>
</body>
</html>
