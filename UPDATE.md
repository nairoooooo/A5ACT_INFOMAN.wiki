<?php
// update.php
header('Content-Type: application/json');
require 'config.php';

// Read PUTed data
$data = json_decode(file_get_contents('php://input'), true);

if (
    !$data || 
    empty($data['id']) || 
    empty($data['make']) || 
    empty($data['model']) || 
    !isset($data['year']) || 
    empty($data['color']) || 
    !isset($data['price'])
) {
    http_response_code(400);
    echo json_encode(['error' => 'All fields are required']);
    exit;
}

try {
    $updateResult = $collection->updateOne(
        ['_id' => new MongoDB\BSON\ObjectId($data['id'])],
        ['$set' => [
            'make' => $data['make'],
            'model' => $data['model'],
            'year' => (int)$data['year'],
            'color' => $data['color'],
            'price' => (float)$data['price'],
            'updated_at' => new MongoDB\BSON\UTCDateTime(time() * 1000)
        ]]
    );

    echo json_encode(['message' => 'Car updated successfully']);
} catch (Exception $e) {
    http_response_code(500);
    echo json_encode(['error' => 'Failed to update car', 'details' => $e->getMessage()]);
}
?>