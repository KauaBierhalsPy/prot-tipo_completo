<?php
header("Content-Type: application/json; charset=UTF-8");

// Armazenamento em memória (simulação)
session_start();
if (!isset($_SESSION["produtos"])) $_SESSION["produtos"] = [];
if (!isset($_SESSION["clientes"])) $_SESSION["clientes"] = [];
if (!isset($_SESSION["pedidos"])) $_SESSION["pedidos"] = [];

$method = $_SERVER["REQUEST_METHOD"];
$path = explode("/", trim($_SERVER["PATH_INFO"] ?? "", "/"));
$resource = $path[0] ?? "";
$id = $path[1] ?? null;

// Função utilitária
function jsonResponse($data, $code=200) {
    http_response_code($code);
    echo json_encode($data);
    exit;
}

// Produtos
if ($resource === "produtos") {
    if ($method === "GET") {
        jsonResponse(array_values($_SESSION["produtos"]));
    }
    if ($method === "POST") {
        $data = json_decode(file_get_contents("php://input"), true);
        $id = count($_SESSION["produtos"]) + 1;
        $data["id"] = $id;
        $_SESSION["produtos"][$id] = $data;
        jsonResponse($data, 201);
    }
    if ($method === "PUT" && $id) {
        $data = json_decode(file_get_contents("php://input"), true);
        if (!isset($_SESSION["produtos"][$id])) jsonResponse(["erro"=>"Produto não encontrado"],404);
        $_SESSION["produtos"][$id] = array_merge($_SESSION["produtos"][$id], $data);
        jsonResponse($_SESSION["produtos"][$id]);
    }
    if ($method === "DELETE" && $id) {
        unset($_SESSION["produtos"][$id]);
        jsonResponse(["mensagem"=>"Produto removido"]);
    }
}

// Clientes
if ($resource === "clientes") {
    if ($method === "GET") {
        jsonResponse(array_values($_SESSION["clientes"]));
    }
    if ($method === "POST") {
        $data = json_decode(file_get_contents("php://input"), true);
        $id = count($_SESSION["clientes"]) + 1;
        $data["id"] = $id;
        $_SESSION["clientes"][$id] = $data;
        jsonResponse($data, 201);
    }
}

// Pedidos
if ($resource === "pedidos") {
    if ($method === "GET") {
        $cliente_id = $_GET["cliente_id"] ?? null;
        $pedidos = array_values($_SESSION["pedidos"]);
        if ($cliente_id) {
            $pedidos = array_filter($pedidos, fn($p)=>$p["cliente_id"]==$cliente_id);
        }
        jsonResponse($pedidos);
    }
    if ($method === "POST") {
        $data = json_decode(file_get_contents("php://input"), true);
        $id = count($_SESSION["pedidos"]) + 1;
        $data["id"] = $id;
        $_SESSION["pedidos"][$id] = $data;
        jsonResponse($data, 201);
    }
}

jsonResponse(["erro"=>"Recurso não encontrado"],404);
