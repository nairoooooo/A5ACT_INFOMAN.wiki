<?php
require 'config.php';
$cars = $collection->find();
?>

<h2>Car List</h2>
<table border="1">
    <tr>
        <th>Make</th>
        <th>Model</th>
        <th>Year</th>
        <th>Color</th>
        <th>Price</th>
    </tr>
    <?php foreach ($cars as $car): ?>
    <tr>
        <td><?= $car['make'] ?? 'N/A' ?></td>
        <td><?= $car['model'] ?? 'N/A' ?></td>
        <td><?= $car['year'] ?? 'N/A' ?></td>
        <td><?= $car['color'] ?? 'N/A' ?></td>
        <td><?= isset($car['price']) ? number_format($car['price'], 2) : 'N/A' ?></td>
    </tr>
    <?php endforeach; ?>
</table>
<p><a href="index.php">Back</a></p>