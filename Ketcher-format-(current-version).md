### Root schema

```
{
	"$schema": "http://json-schema.org/draft-07/schema#",
	"title": "ket",
	"description": "Ketcher format schema",
	"type": "object",
	"required": [
		"root"
	],
	"properties": {
		"root": {
			"type": "object",
			"required": [
				"nodes"
			],
			"properties": {
				"nodes": {
					"type": "array",
					"items": {
						"type": "object",
						"properties": {
							"$ref": {
								"type": "string",
								"anyOf": [
									{
										"pattern": "^mol\\d+"
									},
									{
										"pattern": "^rg[1-9]\\d*"
									}
								]
							}
						}
					}
				}
			}
		}
	},
	"patternProperties": {
		"^rg[1-9]\\d*": {
			"$ref": "#/definitions/rgroup"
		},
		"^mol\\d+": {
			"$ref": "#/definitions/molecule"
		}
	}

```

### Molecule schema

```
		"molecule": {
			"type": "object",
			"required": [
				"atoms",
				"type"
			],
			"properties": {
				"stereoFlag": {
					"title": "Stereo Flag",
					"type": "string",
					"enum": [
						"ABS",
						"AND",
						"OR",
						"Mixed"
					]
				},
				"type": {
					"const": "molecule"
				},
				"atoms": {
					"title": "Atoms",
					"type": "array",
					"items": {
						"anyOf": [
							{
								"$ref": "#/definitions/atom"
							},
							{
								"$ref": "#/definitions/rsite"
							},
							{
								"$ref": "#/definitions/atomlist"
							}
						]
					}
				},
				"bonds": {
					"type": "array",
					"items": {
						"$ref": "#/definitions/bond"
					}
				},
				"highlight": {
					"type": "object",
					"properties": {
						"entityType": {
							"type": "string",
							"enum": [
								"atoms",
								"bonds"
							]
						},
						"bonds": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						},
						"atoms": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						}
					}
				},
				"selection": {
					"type": "object",
					"properties": {
						"entityType": {
							"type": "string",
							"enum": [
								"atoms",
								"bonds"
							]
						},
						"bonds": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						},
						"atoms": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						}
					}
				},
				"sgroups": {
					"$ref": "#/definitions/sgroups"
				}
			}
		}
```

### Atom schema

```
		"atom": {
			"type": "object",
			"required": [
				"label"
			],
			"properties": {
				"label": {
					"anyOf": [
						{
							"$ref": "#/definitions/atom_label"
						},
						{
							"$ref": "#/definitions/hydrogen_isotope_label"
						},
						{
							"$ref": "#/definitions/special_label"
						}
					]
				},
				"location": {
					"type": "array",
					"items": {
						"type": "number",
						"maxItems": 3
					}
				},
				"charge": {
					"type": "integer",
					"minimum": -1000,
					"maximum": 1000
				},
				"explicitValence": {
					"type": "integer",
					"enum": [
						-1,
						0,
						1,
						2,
						3,
						4,
						5,
						6,
						7,
						8,
						9,
						10,
						11,
						12
					]
				},
				"isotope": {
					"type": "integer",
					"minimum": 0
				},
				"radical": {
					"type": "integer",
					"enum": [
						0,
						2,
						1,
						3
					]
				},
				"attachmentPoints": {
					"type": "integer",
					"enum": [
						0,
						1,
						2,
						3
					]
				},
				"stereoParity": {
					"type": "integer",
					"enum": [
						0,
						1,
						2,
						3
					]
				},
				"ringBondCount": {
					"type": "integer",
					"enum": [
						0,
						-2,
						-1,
						2,
						3,
						4
					]
				},
				"substitutionCount": {
					"type": "integer",
					"enum": [
						0,
						-2,
						-1,
						1,
						2,
						3,
						4,
						5,
						6
					]
				},
				"unsaturatedAtom": {
					"type": "boolean"
				},
				"hCount": {
					"title": "H-count",
					"type": "integer",
					"enum": [
						-1,
						0,
						1,
						2,
						3,
						4,
						5
					]
				},
				"mapping": {
					"type": "integer",
					"minimum": 0
				},
				"invRet": {
					"type": "integer",
					"enum": [
						0,
						1,
						2
					]
				},
				"exactChangeFlag": {
					"type": "boolean"
				}
			}
		}
```
### Atom list schema
```
		"atomlist": {
			"type": "object",
			"required": [
				"type",
				"location"
			],
			"properties": {
				"type": {
					"const": "atom-list"
				},
				"notList": {
					"type": "boolean"
				},
				"location": {
					"title": "Location",
					"type": "array",
					"items": {
						"type": "number",
						"maxItems": 3
					}
				},
				"elements": {
					"type": "array",
					"minItems": 2,
					"items": {
						"anyOf": [
							{
								"$ref": "#/definitions/atom_label"
							},
							{
								"$ref": "#/definitions/hydrogen_isotope_label"
							},
							{
								"$ref": "#/definitions/special_label"
							}
						]
					}
				},
				"attachmentPoints": {
					"type": "integer",
					"enum": [
						0,
						1,
						2,
						3
					]
				}
			}
		}
```
### Bond schema

```
		"bond": {
			"type": "object",
			"required": [
				"atoms"
			],
			"properties": {
				"type": {
					"type": "integer",
					"enum": [
						1,
						2,
						3,
						4,
						5,
						6,
						7,
						8,
						9,
						10,
						11,
						12
					]
				},
				"atoms": {
					"title": "Atoms",
					"type": "array",
					"minItems": 2,
					"maxItems": 2,
					"items": {
						"type": "integer"
					}
				},
				"stereo": {
					"title": "Bond stereo type",
					"type": "integer",
					"enum": [
						0,
						1,
						2,
						3
					]
				},
				"topology": {
					"title": "Topology",
					"type": "integer",
					"enum": [
						0,
						1,
						2
					]
				},
				"center": {
					"title": "Reacting Center",
					"type": "integer",
					"enum": [
						0,
						-1,
						1,
						2,
						4,
						8,
						12
					]
				},
				"stereobox": {
					"title": "Stereo box",
					"type": "integer",
					"enum": [
						0,
						1
					]
				}
			}
		}
```
### R-Site schema

```
		"rsite": {
			"type": "object",
			"required": [
				"type",
				"location"
			],
			"properties": {
				"type": {
					"const": "rg-label"
				},
				"location": {
					"type": "array",
					"items": {
						"type": "number",
						"maxItems": 3
					}
				},
				"$refs": {
					"type": "array",
					"items": {
						"type": "string",
						"pattern": "^rg-[1-9]\\d*"
					}
				},
				"attachmentPoints": {
					"type": "integer",
					"enum": [
						0,
						1,
						2,
						3
					]
				}
			}
		}
```
### S-Groups schema

```
		"sgroups": {
			"type": "array",
			"items": {
				"required": [
					"atoms",
					"type"
				],
				"properties": {
					"atoms": {
						"type": "array",
						"items": {
							"type": "integer"
						}
					},
					"type": {
						"type": "string",
						"enum": [
							"GEN",
							"MUL",
							"SRU",
							"SUP",
							"DAT"
						]
					}
				},
				"if": {
					"properties": {
						"type": {
							"const": "MUL"
						}
					}
				},
				"then": {
					"required": [
						"mul"
					],
					"properties": {
						"mul": {
							"type": "integer",
							"minimum": 1,
							"maximum": 1000
						}
					}
				},
				"if": {
					"properties": {
						"type": {
							"const": "SRU"
						}
					}
				},
				"then": {
					"required": [
						"subscript",
						"connectivity"
					],
					"properties": {
						"subscript": {
							"type": "string",
							"pattern": "^[a-zA-Z]$"
						},
						"connectivity": {
							"type": "string",
							"enum": [
								"HT",
								"HH",
								"EU"
							]
						}
					}
				},
				"if": {
					"properties": {
						"type": {
							"const": "SUP"
						}
					}
				},
				"then": {
					"required": [
						"type"
					],
					"properties": {
						"type": {
							"type": "string",
							"minLength": 1
						}
					}
				},
				"if": {
					"properties": {
						"type": {
							"const": "DAT"
						}
					}
				},
				"then": {
					"required": [
						"context",
						"fieldName",
						"fieldValue"
					],
					"properties": {
						"context": {
							"enum": [
								"Fragment",
								"Multifragment",
								"Bond",
								"Atom",
								"Group"
							]
						},
						"fieldName": {
							"type": "string",
							"minLength": 1
						},
						"fieldValue": {
							"type": "string",
							"minLength": 1
						},
						"display": {
							"type": "boolean"
						},
						"placement": {
							"type": "boolean"
						},
						"bonds": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						}
					}
				}
			}
		}
```
### R-Group

```
		"rgroup": {
			"type": "object",
			"required": [
				"rlogic"
			],
			"properties": {
				"rlogic": {
					"type": "object",
					"properties": {
						"number": {
							"type": "integer",
							"minimum": 1
						}
					}
				},
				"type": {
					"const": "rgroup"
				},
				"atoms": {
					"title": "Atoms",
					"type": "array",
					"items": {
						"anyOf": [
							{
								"$ref": "#/definitions/atom"
							},
							{
								"$ref": "#/definitions/rsite"
							},
							{
								"$ref": "#/definitions/atomlist"
							}
						]
					}
				},
				"bonds": {
					"type": "array",
					"items": {
						"$ref": "#/definitions/bond"
					}
				},
				"highlight": {
					"type": "object",
					"properties": {
						"entityType": {
							"type": "string",
							"enum": [
								"atoms",
								"bonds"
							]
						},
						"bonds": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						},
						"atoms": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						}
					}
				},
				"selection": {
					"type": "object",
					"properties": {
						"entityType": {
							"type": "string",
							"enum": [
								"atoms",
								"bonds"
							]
						},
						"bonds": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						},
						"atoms": {
							"type": "array",
							"items": {
								"type": "integer"
							}
						}
					}
				},
				"sgroups": {
					"$ref": "#/definitions/sgroups"
				}
			}
		}

```
### Atom labels schemas

```
		"special_label": {
			"type": "string",
			"enum": [
				"A",
				"AH",
				"Q",
				"QH",
				"M",
				"MH",
				"X",
				"XH",
				"H+",
				"R",
				"Pol",
				"G",
				"GH",
				"G*",
				"GH*",
				"ACY",
				"ACH",
				"ABC",
				"ABH",
				"AYL",
				"AYH",
				"ALK",
				"ALH",
				"AEL",
				"AEH",
				"AHC",
				"AHH",
				"AOX",
				"AOH",
				"CYC",
				"CYH",
				"CXX",
				"CXH",
				"CBC",
				"CBH",
				"ARY",
				"ARH",
				"CAL",
				"CAH",
				"CEL",
				"CEH",
				"CHC",
				"CHH",
				"HAR",
				"HAH"
			]
		},
		"hydrogen_isotope_label": {
			"type": "string",
			"enum": [
				"D",
				"T"
			]
		},
		"atom_label": {
			"type": "string",
			"enum": [
				"H",
				"He",
				"Li",
				"Be",
				"B",
				"C",
				"N",
				"O",
				"F",
				"Ne",
				"Na",
				"Mg",
				"Al",
				"Si",
				"P",
				"S",
				"Cl",
				"Ar",
				"K",
				"Ca",
				"Sc",
				"Ti",
				"V",
				"Cr",
				"Mn",
				"Fe",
				"Co",
				"Ni",
				"Cu",
				"Zn",
				"Ga",
				"Ge",
				"As",
				"Se",
				"Br",
				"Kr",
				"Rb",
				"Sr",
				"Y",
				"Zr",
				"Nb",
				"Mo",
				"Tc",
				"Ru",
				"Rh",
				"Pd",
				"Ag",
				"Cd",
				"In",
				"Sn",
				"Sb",
				"Te",
				"I",
				"Xe",
				"Cs",
				"Ba",
				"La",
				"Ce",
				"Pr",
				"Nd",
				"Pm",
				"Sm",
				"Eu",
				"Gd",
				"Tb",
				"Dy",
				"Ho",
				"Er",
				"Tm",
				"Yb",
				"Lu",
				"Hf",
				"Ta",
				"W",
				"Re",
				"Os",
				"Ir",
				"Pt",
				"Au",
				"Hg",
				"Tl",
				"Pb",
				"Bi",
				"Po",
				"At",
				"Rn",
				"Fr",
				"Ra",
				"Ac",
				"Th",
				"Pa",
				"U",
				"Np",
				"Pu",
				"Am",
				"Cm",
				"Bk",
				"Cf",
				"Es",
				"Fm",
				"Md",
				"No",
				"Lr",
				"Rf",
				"Db",
				"Sg",
				"Bh",
				"Hs",
				"Mt",
				"Ds",
				"Rg",
				"Cn",
				"Nh",
				"Fl",
				"Mc",
				"Lv",
				"Ts",
				"Og"
			]
		}
	}
```
