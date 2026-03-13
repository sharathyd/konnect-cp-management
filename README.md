# Konnect Control Plane Management

This document provides example commands to interact with **Kong Konnect** for managing control planes, groups, teams, and roles.

---

## Table of Contents

- [Export Konnect Token](#export-konnect-token)
- [Fetch Control Plane Information](#fetch-control-plane-information)
- [Ping Konnect Control Plane using decK](#ping-konnect-control-plane-using-deck)
- [Fetch All Services in Control Plane](#fetch-all-services-in-control-plane)
- [Fetch All Control Planes](#fetch-all-control-planes)
- [Add Control Plane to a Control Plane Group](#add-control-plane-to-a-control-plane-group)
- [Create a Control Plane](#create-a-control-plane)
- [Delete a Control Plane](#delete-a-control-plane)
- [Create a Control Plane Group](#create-a-control-plane-group)
- [List Members of a Control Plane Group](#list-members-of-a-control-plane-group)
- [Remove Members from a Control Plane Group](#remove-members-from-a-control-plane-group)
- [Check if Control Plane is a Member of a Group](#check-if-control-plane-is-a-member-of-a-group)
- [List All Users](#list-all-users)
- [List Team Roles](#list-team-roles)
- [Add User to Team](#add-user-to-team)
- [Remove User from Team](#remove-user-from-team)
- [Assign Role to User](#assign-role-to-user)
- [Assign Role to Team](#assign-role-to-team)
- [Remove Role from Team](#remove-role-from-team)
- [Create a Team](#create-a-team)
- [List Teams](#list-teams)

---

## Export Konnect Token

```bash
export KONNECT_TOKEN=<konnect_token>
```

## Fetch Control Plane Information

```bash
curl -X GET 'https://us.api.konghq.com/v2/control-planes/d77ea243-931f-4669-9bd0-07ed71196ddc' --header 'Authorization: Bearer $KONNECT_TOKEN'
```

## Ping Konnect Control Plane using decK

```bash
deck gateway ping   --konnect-control-plane-name="kong-hybrid-test"   --konnect-token="$KONNECT_TOKEN"
```

## Fetch All Services in Control Plane

```bash
curl -X GET 'https://us.api.konghq.com/v2/control-planes/d77ea243-931f-4669-9bd0-07ed71196ddc/core-entities/services' --header 'Authorization: Bearer $KONNECT_TOKEN' | jq
```

## Fetch All Control Planes

```bash
curl -X GET "https://us.api.konghq.com/v2/control-planes" -H "Authorization: Bearer $KONNECT_TOKEN"
```

```bash
export KONNECT_CONTROL_PLANE_URL=https://us.api.konghq.com
export CONTROL_PLANE_GROUP_ID=91dfa56e-35d5-467f-85c6-861fb8b73c91
```

## Add Control Plane to a Control Plane Group

```bash
curl -X POST "$KONNECT_CONTROL_PLANE_URL/v2/control-planes/$CONTROL_PLANE_GROUP_ID/group-memberships/add"     -H "Authorization: Bearer $KONNECT_TOKEN"    -H "Content-Type: application/json"     --json '{
      "members": [
        { "id": "737cb63c-cbeb-4c49-abba-620f69049f48" }
      ]
    }'
```

## Create a Control Plane

```bash
curl -X POST "https://us.api.konghq.com/v2/control-planes"   -H "Authorization: Bearer $KONNECT_TOKEN"   -H "Content-Type: application/json"   --json '{
    "name": "Test Control Plane",
    "description": "A test control plane for exploration.",
    "cluster_type": "CLUSTER_TYPE_CONTROL_PLANE",
    "cloud_gateway": false,
    "proxy_urls": [{"host": "example.com", "port": 443, "protocol": "https"}],
    "labels": {"env": "test"}
  }'
```

## Delete a Control Plane

```bash
curl -X DELETE "https://us.api.konghq.com/v2/control-planes/4e3ad914-810d-4d4b-aee9-6ca7b1cb3992" -H "Authorization: Bearer $KONNECT_TOKEN"
```

## Create a Control Plane Group

```bash
curl -X POST "https://us.api.konghq.com/v2/control-planes"   -H "Authorization: Bearer $KONNECT_TOKEN"   -H "Content-Type: application/json"   --json '{ "name": "CPG", "cluster_type": "CLUSTER_TYPE_CONTROL_PLANE_GROUP" }'
```

## List Members of a Control Plane Group

```bash
curl -X GET 'https://us.api.konghq.com/v2/control-planes/91dfa56e-35d5-467f-85c6-861fb8b73c91/group-memberships' --header 'Authorization: Bearer $KONNECT_TOKEN'
```

## Remove Members from a Control Plane Group

```bash
curl -X POST "$KONNECT_CONTROL_PLANE_URL/v2/control-planes/$CONTROL_PLANE_GROUP_ID/group-memberships/remove"     -H "Authorization: Bearer $KONNECT_TOKEN"    -H "Content-Type: application/json"     --json '{
      "members": [
        { "id": "737cb63c-cbeb-4c49-abba-620f69049f48" }
      ]
    }'
```

## Check if Control Plane is a Member of a Group

```bash
curl -X GET 'https://us.api.konghq.com/v2/control-planes/91dfa56e-35d5-467f-85c6-861fb8b73c91/group-member-status' --header 'Authorization: Bearer $KONNECT_TOKEN'
```

## List All Users

```bash
curl -X GET "https://us.api.konghq.com/v2/users" -H "Authorization: Bearer $KONNECT_TOKEN"
```

## List Team Roles

```bash
curl -X GET "https://us.api.konghq.com/v2/teams/61baf412-3dbf-4cc0-b458-0688931259fa/assigned-roles" -H "Authorization: Bearer $KONNECT_TOKEN" | jq

curl -X GET "https://us.api.konghq.com/v2/teams/479c03f1-14ce-41eb-8e06-aeee7605f120/assigned-roles" -H "Authorization: Bearer $KONNECT_TOKEN" | jq
```

## Add User to Team

```bash
curl -X POST "https://us.api.konghq.com/v2/teams/61baf412-3dbf-4cc0-b458-0688931259fa/users" -H "Authorization: Bearer $KONNECT_TOKEN"
```

## Remove User from Team

```bash
curl -X DELETE "https://us.api.konghq.com/v3/teams/479c03f1-14ce-41eb-8e06-aeee7605f120/users/5becbe92-3ca4-428a-a299-a655e3eb5ed1" -H "Authorization: Bearer $KONNECT_TOKEN"
```

## Assign Role to User

```bash
curl -X POST "https://us.api.konghq.com/v3/users/5becbe92-3ca4-428a-a299-a655e3eb5ed1/assigned-roles"   -H "Authorization: Bearer $KONNECT_TOKEN"   --data '{ "role_name": "Viewer", "entity_id": "*", "entity_type_name": "API Products", "entity_region": "us" }'
```

## Assign Role to Team

```bash
curl -X POST "https://us.api.konghq.com/v3/teams/479c03f1-14ce-41eb-8e06-aeee7605f120/assigned-roles"   -H "Authorization: Bearer $KONNECT_TOKEN"   -H "Content-Type: application/json"   --data '{
    "role_name": "Viewer",
    "entity_id": "*",
    "entity_type_name": "API Products",
    "entity_region": "us"
  }'
```

Example Response:
```json
{
  "id": "d3ef78ee-37ce-49f3-98c1-cff7d5a1140c",
  "role_name": "Viewer",
  "entity_id": "*",
  "entity_type_name": "API Products",
  "entity_region": "us"
}
```

## Remove Role from Team

```bash
curl -X DELETE "https://us.api.konghq.com/v3/teams/479c03f1-14ce-41eb-8e06-aeee7605f120/assigned-roles/d3ef78ee-37ce-49f3-98c1-cff7d5a1140c" -H "Authorization: Bearer $KONNECT_TOKEN"
```

## Create a Team

```bash
curl -X POST https://us.api.konghq.com/v2/teams   -H "Authorization: Bearer $KONNECT_TOKEN"   -H "Content-Type: application/json"   -d '{ "name": "Payments Team", "description": "Team for payment APIs" }'
```

## List Teams

```bash
curl -X GET "https://us.api.konghq.com/v2/teams" -H "Authorization: Bearer $KONNECT_TOKEN"
```

