# Empire-bet<?php
session_start();

// Simple in-memory storage (for demo - in real app use MySQL)
if (!isset($_SESSION['users'])) {
    $_SESSION['users'] = [];
    $_SESSION['bets'] = [];
    $_SESSION['next_user_id'] = 1;
}

// Sample 17 matches like SportPesa Mega Jackpot
$matches = [
    1 => ["home" => "Arsenal", "away" => "Chelsea", "o1" => 2.10, "ox" => 3.40, "o2" => 3.20],
    2 => ["home" => "Man Utd", "away" => "Liverpool", "o1" => 2.50, "ox" => 3.30, "o2" => 2.80],
    3 => ["home" => "Real Madrid", "away" => "Barcelona", "o1" => 2.00, "ox" => 3.60, "o2" => 3.50],
    4 => ["home" => "Bayern", "away" => "Dortmund", "o1" => 1.70, "ox" => 4.00, "o2" => 4.50],
    5 => ["home" => "PSG", "away" => "Marseille", "o1" => 1.40, "ox" => 4.80, "o2" => 7.00],
    6 => ["home" => "Juventus", "away" => "Inter", "o1" => 2.20, "ox" => 3.50, "o2" => 3.00],
    7 => ["home" => "Man City", "away" => "Tottenham", "o1" => 1.60, "ox" => 4.20, "o2" => 5.00],
    8 => ["home" => "Ajax", "away" => "PSV", "o1" => 2.00, "ox" => 3.70, "o2" => 3.40],
    9 => ["home" => "Celtic", "away" => "Rangers", "o1" => 2.30, "ox" => 3.40, "o2" => 2.90],
    10 => ["home" => "Porto", "away" => "Benfica", "o1" => 2.10, "ox" => 3.50, "o2" => 3.30],
    11 => ["home" => "Galatasaray", "away" => "Fenerbahce", "o1" => 2.40, "ox" => 3.60, "o2" => 2.70],
    12 => ["home" => "River Plate", "away" => "Boca Juniors", "o1" => 2.00, "ox" => 3.40, "o2" => 3.60],
    13 => ["home" => "Flamengo", "away" => "Palmeiras", "o1" => 2.10, "ox" => 3.50, "o2" => 3.30],
    14 => ["home" => "Al Ahly", "away" => "Zamalek", "o1" => 2.20, "ox" => 3.30, "o2" => 3.10],
    15 => ["home" => "Kaizer Chiefs", "away" => "Orlando Pirates", "o1" => 2.50, "ox" => 3.20, "o2" => 2.80],
    16 => ["home" => "Gor Mahia", "away" => "AFC Leopards", "o1" => 1.90, "ox" => 3.60, "o2" => 3.80],
    17 => ["home" => "Tusker", "away" => "Ulinzi Stars", "o1" => 2.00, "ox" => 3.40, "o2" => 3.50],
];

// Handle actions
$msg = "";
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $action = $_POST['action'] ?? '';

    if ($action === 'register') {
        $user = $_POST['username'];
        $pass = $_POST['password'];
        if (array_key_exists($user, $_SESSION['users'])) {
            $msg = "Username already exists!";
        } else {
            $_SESSION['users'][$user] = [
                'id' => $_SESSION['next_user_id']++,
                'password' => password_hash($pass, PASSWORD_DEFAULT),
                'balance' => 1000.00
            ];
            $msg = "Registered successfully! Now login.";
        }
    }

    if ($action === 'login') {
        $user = $_POST['username'];
        $pass = $_POST['password'];
        if (isset($_SESSION['users'][$user]) && password_verify($pass, $_SESSION['users'][$user]['password'])) {
            $_SESSION['logged_in
