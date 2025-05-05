<?php
// create.php
require 'config.php';

// Get raw JSON input if the content type is JSON
$jsonData = file_get_contents('php://input');
$data = json_decode($jsonData, true);

// If no JSON data, use regular POST
if ($data === null) {
    $data = $_POST;
}

// Check if form is submitted
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Validate required fields
    $requiredFields = ['make', 'model', 'year', 'color', 'price'];
    $missingFields = [];
    
    foreach ($requiredFields as $field) {
        if (empty($data[$field])) {
            $missingFields[] = $field;
        }
    }
    
    if (!empty($missingFields)) {
        http_response_code(400);
        echo "Missing required fields: " . implode(', ', $missingFields);
        exit;
    }
    
    try {
        // Prepare car data
        $carData = [
            'make' => $data['make'],
            'model' => $data['model'],
            'year' => (int)$data['year'],
            'color' => $data['color'],
            'price' => (float)$data['price'],
            'created_at' => new MongoDB\BSON\UTCDateTime(time() * 1000)
        ];
        
        // Insert car into database
        $insertResult = $collection->insertOne($carData);
        
        // Return success response
        http_response_code(201);
        header('Content-Type: application/json');
        echo json_encode([
            'success' => true,
            'insertedId' => (string)$insertResult->getInsertedId()
        ]);
        exit;
    } catch (Exception $e) {
        http_response_code(500);
        header('Content-Type: application/json');
        echo json_encode([
            'success' => false,
            'error' => $e->getMessage()
        ]);
        exit;
    }
} else {
    // Method not allowed
    http_response_code(405);
    header('Content-Type: application/json');
    echo json_encode([
        'success' => false,
        'error' => 'Method not allowed'
    ]);
    exit;
}
?>