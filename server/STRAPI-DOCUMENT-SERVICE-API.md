# Strapi 5 Document Service API Reference

## Overview

The Document Service API is the primary API for performing CRUD operations in Strapi 5. It replaces the Entity Service API from v4 and provides enhanced functionality for managing documents with support for internationalization, draft/publish workflows, and more granular control.

## Key Concepts

- **Document ID**: Uses 24-character alphanumeric `documentId` instead of numeric `id`
- **Locale Support**: Built-in internationalization support
- **Draft & Publish**: Native support for content workflows
- **Version Management**: Handles different document states and versions

## API Reference

### Accessing the Document Service

```typescript
// Access document service for a content type
const documents = strapi.documents('api::restaurant.restaurant');

// Or use strapi.db for database-level operations
```

## CRUD Operations

### findOne()

Retrieve a specific document by its `documentId`.

```typescript
// Basic usage
const document = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm'
});

// With population
const document = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  populate: {
    category: {
      fields: ['name', 'slug']
    },
    chef: {
      populate: {
        avatar: {
          fields: ['url', 'alternativeText']
        }
      }
    }
  }
});

// With locale specification
const document = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: 'fr'
});

// With status specification
const document = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  status: 'draft' // or 'published'
});
```

### findFirst()

Find the first document matching the specified parameters.

```typescript
// Find first published restaurant
const restaurant = await strapi.documents('api::restaurant.restaurant').findFirst({
  status: 'published'
});

// Find first restaurant with specific criteria
const restaurant = await strapi.documents('api::restaurant.restaurant').findFirst({
  filters: {
    name: { $containsi: 'pizza' }
  },
  populate: {
    category: true
  }
});

// Find first restaurant in specific locale
const restaurant = await strapi.documents('api::restaurant.restaurant').findFirst({
  locale: 'fr',
  status: 'published'
});
```

### findMany()

Find multiple documents with filtering, sorting, and pagination.

```typescript
// Basic find many
const { data, meta } = await strapi.documents('api::restaurant.restaurant').findMany({});

// With filters and population
const { data, meta } = await strapi.documents('api::restaurant.restaurant').findMany({
  filters: {
    name: { $containsi: 'restaurant' },
    category: {
      name: { $eq: 'Italian' }
    }
  },
  populate: {
    category: {
      fields: ['name', 'slug']
    },
    chef: {
      fields: ['name'],
      populate: {
        avatar: {
          fields: ['url', 'alternativeText']
        }
      }
    }
  },
  sort: { createdAt: 'desc' },
  pagination: {
    page: 1,
    pageSize: 10
  }
});

// Find in specific locale
const { data, meta } = await strapi.documents('api::restaurant.restaurant').findMany({
  locale: 'fr',
  status: 'published'
});

// Find across all locales
const { data, meta } = await strapi.documents('api::restaurant.restaurant').findMany({
  locale: '*'
});
```

### create()

Create a new document. Documents are created as drafts by default.

```typescript
// Basic creation
const newRestaurant = await strapi.documents('api::restaurant.restaurant').create({
  data: {
    name: 'New Restaurant',
    description: 'A great place to eat',
    address: '123 Main St'
  }
});

// Create with relations
const newRestaurant = await strapi.documents('api::restaurant.restaurant').create({
  data: {
    name: 'New Restaurant',
    description: 'A great place to eat',
    category: 'xyz123abc456def789ghi012', // documentId of category
    chef: 'abc456def789ghi012jkl345'      // documentId of chef
  }
});

// Create in specific locale
const newRestaurant = await strapi.documents('api::restaurant.restaurant').create({
  data: {
    name: 'Nouveau Restaurant',
    description: 'Un excellent endroit pour manger'
  },
  locale: 'fr'
});

// Create with status (requires Draft & Publish disabled)
const newRestaurant = await strapi.documents('api::restaurant.restaurant').create({
  data: {
    name: 'Published Restaurant'
  },
  status: 'published'
});
```

### update()

Update an existing document.

```typescript
// Basic update
const updatedRestaurant = await strapi.documents('api::restaurant.restaurant').update({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  data: {
    name: 'Updated Restaurant Name',
    description: 'Updated description'
  }
});

// Update specific locale
const updatedRestaurant = await strapi.documents('api::restaurant.restaurant').update({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: 'fr',
  data: {
    name: 'Restaurant Mis à Jour'
  }
});

// Update with relations
const updatedRestaurant = await strapi.documents('api::restaurant.restaurant').update({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  data: {
    name: 'Updated Restaurant',
    category: 'new123category456id789',
    chef: null // Remove relation
  }
});

// Update specific status version
const updatedRestaurant = await strapi.documents('api::restaurant.restaurant').update({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  status: 'draft',
  data: {
    name: 'Draft Update'
  }
});
```

### delete()

Delete a document or specific locale/status version.

```typescript
// Delete entire document (all locales and versions)
const deletedRestaurant = await strapi.documents('api::restaurant.restaurant').delete({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm'
});

// Delete specific locale
const deletedRestaurant = await strapi.documents('api::restaurant.restaurant').delete({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: 'fr'
});

// Delete specific status version
const deletedRestaurant = await strapi.documents('api::restaurant.restaurant').delete({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  status: 'draft'
});
```

### count()

Count documents matching specified parameters.

```typescript
// Count all documents
const count = await strapi.documents('api::restaurant.restaurant').count();

// Count with filters
const count = await strapi.documents('api::restaurant.restaurant').count({
  filters: {
    name: { $containsi: 'pizza' },
    category: {
      name: { $eq: 'Italian' }
    }
  }
});

// Count in specific locale
const count = await strapi.documents('api::restaurant.restaurant').count({
  locale: 'fr',
  status: 'published'
});
```

## Draft & Publish Operations

### publish()

Publish a draft version of a document.

```typescript
// Publish a document
const publishedRestaurant = await strapi.documents('api::restaurant.restaurant').publish({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm'
});

// Publish specific locale
const publishedRestaurant = await strapi.documents('api::restaurant.restaurant').publish({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: 'fr'
});

// Publish multiple locales
const publishedRestaurant = await strapi.documents('api::restaurant.restaurant').publish({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: ['en', 'fr', 'es']
});
```

### unpublish()

Remove the published status from a document.

```typescript
// Unpublish a document
const unpublishedRestaurant = await strapi.documents('api::restaurant.restaurant').unpublish({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm'
});

// Unpublish specific locale
const unpublishedRestaurant = await strapi.documents('api::restaurant.restaurant').unpublish({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: 'fr'
});
```

### discardDraft()

Discard draft changes and revert to the published version.

```typescript
// Discard draft changes
const restoredRestaurant = await strapi.documents('api::restaurant.restaurant').discardDraft({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm'
});

// Discard draft for specific locale
const restoredRestaurant = await strapi.documents('api::restaurant.restaurant').discardDraft({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  locale: 'fr'
});
```

## Usage in Controllers

### Custom Controller with Document Service

```typescript
import { createCoreController } from '@strapi/strapi/factories';

export default createCoreController('api::restaurant.restaurant', ({ strapi }) => ({
  // Custom find with enhanced logic
  async find(ctx) {
    const { locale, status, ...query } = ctx.query;
    
    const { data, meta } = await strapi.documents('api::restaurant.restaurant').findMany({
      ...query,
      locale: locale || 'en',
      status: status || 'published',
      populate: {
        category: {
          fields: ['name', 'slug']
        },
        chef: {
          fields: ['name'],
          populate: {
            avatar: {
              fields: ['url', 'alternativeText']
            }
          }
        }
      }
    });

    return { data, meta };
  },

  // Custom findOne with error handling
  async findOne(ctx) {
    const { documentId } = ctx.params;
    const { locale, status } = ctx.query;

    try {
      const document = await strapi.documents('api::restaurant.restaurant').findOne({
        documentId,
        locale: locale || 'en',
        status: status || 'published',
        populate: {
          category: true,
          chef: {
            populate: {
              avatar: true
            }
          }
        }
      });

      if (!document) {
        return ctx.notFound('Restaurant not found');
      }

      return { data: document };
    } catch (error) {
      strapi.log.error('Error finding restaurant:', error);
      return ctx.internalServerError('Unable to fetch restaurant');
    }
  },

  // Custom create with validation
  async create(ctx) {
    const { data } = ctx.request.body;
    const { locale } = ctx.query;

    // Custom validation
    if (!data.name || data.name.trim().length === 0) {
      return ctx.badRequest('Restaurant name is required');
    }

    try {
      const newRestaurant = await strapi.documents('api::restaurant.restaurant').create({
        data: {
          ...data,
          createdBy: ctx.state.user?.documentId
        },
        locale: locale || 'en'
      });

      return { data: newRestaurant };
    } catch (error) {
      strapi.log.error('Error creating restaurant:', error);
      return ctx.internalServerError('Unable to create restaurant');
    }
  },

  // Custom update with ownership check
  async update(ctx) {
    const { documentId } = ctx.params;
    const { data } = ctx.request.body;
    const { locale } = ctx.query;

    try {
      // Check if restaurant exists and user has permission
      const existingRestaurant = await strapi.documents('api::restaurant.restaurant').findOne({
        documentId,
        locale: locale || 'en'
      });

      if (!existingRestaurant) {
        return ctx.notFound('Restaurant not found');
      }

      const updatedRestaurant = await strapi.documents('api::restaurant.restaurant').update({
        documentId,
        locale: locale || 'en',
        data: {
          ...data,
          updatedBy: ctx.state.user?.documentId
        }
      });

      return { data: updatedRestaurant };
    } catch (error) {
      strapi.log.error('Error updating restaurant:', error);
      return ctx.internalServerError('Unable to update restaurant');
    }
  }
}));
```

## Usage in Services

### Custom Service with Document Operations

```typescript
import { createCoreService } from '@strapi/strapi/factories';

export default createCoreService('api::restaurant.restaurant', ({ strapi }) => ({
  // Find restaurants by category
  async findByCategory(categorySlug: string, locale = 'en') {
    const { data } = await strapi.documents('api::restaurant.restaurant').findMany({
      filters: {
        category: {
          slug: { $eq: categorySlug }
        }
      },
      locale,
      status: 'published',
      populate: {
        category: {
          fields: ['name', 'slug']
        },
        chef: {
          fields: ['name']
        }
      }
    });

    return data;
  },

  // Find featured restaurants
  async findFeatured(limit = 5, locale = 'en') {
    const { data } = await strapi.documents('api::restaurant.restaurant').findMany({
      filters: {
        featured: { $eq: true }
      },
      locale,
      status: 'published',
      sort: { featuredOrder: 'asc' },
      pagination: {
        page: 1,
        pageSize: limit
      },
      populate: {
        category: true,
        chef: true
      }
    });

    return data;
  },

  // Bulk publish restaurants
  async bulkPublish(documentIds: string[], locale = 'en') {
    const results = [];

    for (const documentId of documentIds) {
      try {
        const published = await strapi.documents('api::restaurant.restaurant').publish({
          documentId,
          locale
        });
        results.push({ documentId, success: true, data: published });
      } catch (error) {
        results.push({ documentId, success: false, error: error.message });
      }
    }

    return results;
  },

  // Get restaurant statistics
  async getStatistics(locale = 'en') {
    const [total, published, draft] = await Promise.all([
      strapi.documents('api::restaurant.restaurant').count({ locale }),
      strapi.documents('api::restaurant.restaurant').count({ locale, status: 'published' }),
      strapi.documents('api::restaurant.restaurant').count({ locale, status: 'draft' })
    ]);

    return {
      total,
      published,
      draft,
      locale
    };
  }
}));
```

## Advanced Patterns

### Transaction-Like Operations

```typescript
// Service method with rollback capability
async createRestaurantWithChef(restaurantData, chefData, locale = 'en') {
  let createdChef, createdRestaurant;

  try {
    // Create chef first
    createdChef = await strapi.documents('api::chef.chef').create({
      data: chefData,
      locale
    });

    // Create restaurant with chef reference
    createdRestaurant = await strapi.documents('api::restaurant.restaurant').create({
      data: {
        ...restaurantData,
        chef: createdChef.documentId
      },
      locale
    });

    return { restaurant: createdRestaurant, chef: createdChef };
  } catch (error) {
    // Cleanup on error
    if (createdChef) {
      await strapi.documents('api::chef.chef').delete({
        documentId: createdChef.documentId
      });
    }
    throw error;
  }
}
```

### Locale Management

```typescript
// Create document in multiple locales
async createMultiLocaleRestaurant(baseData, localeData) {
  const createdVersions = {};

  // Create base version (usually in default locale)
  const baseRestaurant = await strapi.documents('api::restaurant.restaurant').create({
    data: baseData,
    locale: 'en'
  });

  createdVersions.en = baseRestaurant;

  // Create localized versions
  for (const [locale, data] of Object.entries(localeData)) {
    try {
      const localizedVersion = await strapi.documents('api::restaurant.restaurant').create({
        data: {
          ...baseData,
          ...data
        },
        locale
      });
      createdVersions[locale] = localizedVersion;
    } catch (error) {
      strapi.log.error(`Error creating ${locale} version:`, error);
    }
  }

  return createdVersions;
}
```

### Content Workflow Management

```typescript
// Service for managing content workflow
async submitForReview(documentId: string, locale = 'en') {
  // Update document with review status
  const updated = await strapi.documents('api::restaurant.restaurant').update({
    documentId,
    locale,
    status: 'draft',
    data: {
      reviewStatus: 'pending',
      submittedForReviewAt: new Date().toISOString()
    }
  });

  // Notify reviewers (implement your notification logic)
  await this.notifyReviewers(documentId, locale);

  return updated;
}

async approveForPublishing(documentId: string, locale = 'en') {
  // Update review status
  await strapi.documents('api::restaurant.restaurant').update({
    documentId,
    locale,
    status: 'draft',
    data: {
      reviewStatus: 'approved',
      approvedAt: new Date().toISOString()
    }
  });

  // Publish the document
  const published = await strapi.documents('api::restaurant.restaurant').publish({
    documentId,
    locale
  });

  return published;
}
```

## Migration from Entity Service

### Key Differences

```typescript
// ❌ Entity Service API (Strapi v4)
const restaurant = await strapi.entityService.findOne('api::restaurant.restaurant', id, {
  populate: ['category', 'chef']
});

// ✅ Document Service API (Strapi v5)
const restaurant = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm',
  populate: {
    category: {
      fields: ['name', 'slug']
    },
    chef: {
      fields: ['name']
    }
  }
});
```

### Parameter Updates

```typescript
// ❌ Old approach
const restaurants = await strapi.entityService.findMany('api::restaurant.restaurant', {
  filters: { name: { $contains: 'pizza' } },
  populate: ['category'],
  sort: 'name:asc',
  start: 0,
  limit: 10
});

// ✅ New approach
const { data, meta } = await strapi.documents('api::restaurant.restaurant').findMany({
  filters: { name: { $contains: 'pizza' } },
  populate: {
    category: {
      fields: ['name', 'slug']
    }
  },
  sort: { name: 'asc' },
  pagination: {
    page: 1,
    pageSize: 10
  }
});
```

## Best Practices

### 1. Use DocumentId Consistently

```typescript
// ✅ Always use documentId for document operations
const restaurant = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId: 'a1b2c3d4e5f6g7h8i9j0klm'
});

// ✅ Store documentId in relations
await strapi.documents('api::review.review').create({
  data: {
    content: 'Great food!',
    restaurant: restaurant.documentId // Use documentId, not id
  }
});
```

### 2. Handle Locales Appropriately

```typescript
// ✅ Specify locale explicitly
const restaurant = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId,
  locale: ctx.query.locale || 'en'
});

// ✅ Handle missing locale versions
const restaurant = await strapi.documents('api::restaurant.restaurant').findOne({
  documentId,
  locale: requestedLocale
});

if (!restaurant && requestedLocale !== 'en') {
  // Fallback to default locale
  restaurant = await strapi.documents('api::restaurant.restaurant').findOne({
    documentId,
    locale: 'en'
  });
}
```

### 3. Optimize Population

```typescript
// ✅ Specify exactly what you need
const restaurants = await strapi.documents('api::restaurant.restaurant').findMany({
  populate: {
    category: {
      fields: ['name', 'slug'] // Only needed fields
    },
    chef: {
      fields: ['name'],
      populate: {
        avatar: {
          fields: ['url', 'alternativeText']
        }
      }
    }
  }
});
```

### 4. Error Handling

```typescript
// ✅ Proper error handling
async findRestaurant(documentId: string, locale = 'en') {
  try {
    const restaurant = await strapi.documents('api::restaurant.restaurant').findOne({
      documentId,
      locale,
      status: 'published'
    });

    if (!restaurant) {
      throw new Error('Restaurant not found');
    }

    return restaurant;
  } catch (error) {
    if (error.message.includes('Invalid documentId format')) {
      throw new Error('Invalid restaurant ID format');
    }
    throw error;
  }
}
```

## Key Takeaways

1. **Document ID**: Use 24-character `documentId` instead of numeric `id`
2. **Locale Support**: Built-in internationalization with explicit locale handling
3. **Status Management**: Native draft/publish workflow support
4. **Population**: More explicit population with granular field control
5. **Return Format**: `findMany` returns `{ data, meta }` structure
6. **Migration**: Significant API changes from Entity Service in v4